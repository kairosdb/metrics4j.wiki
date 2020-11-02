This wiki is to describe how the TimestampCounter works.

**The Problem:**  This was originally written to solve a problem with an event system.  We wanted to make sure consumers received all the messages that were produced into a topic.  Just counting the events doesn't work as the consumer may read the events at some time after they were produced so your producer and consumer metrics will always be a bit off.

**The Solution:**  The solution is to add a timestamp to each event as it is produced.  The consumer and producer reads the timestamp and reports a metric based on the timestamp read.  The problem is to not overwrite previous metrics, so each time a count is reported the timestamp is altered slightly.

**How It Works:**  Every timestamp that is reported goes through the following process
1. The timestamp is truncated to the minute.
1. The timestamp is used as a bucket that contains a count for all timestamps with the same truncated time.
1. Counts for all the various timestamp are collected and then reported.
1. When reported the current timestamp is used to compute an offset for the bucket timestamp.  The offset is some amount of milliseconds that is less that 60,000 so the reported time still falls within the minute of the bucket time.

**The Offset Calculation:**  The offset calculation is configurable but by default the offset will change every 20 sec, so as long as you don't report metrics more frequent than 20 sec it will not overwrite a previous timestamp for about 2 weeks.

The calculation uses epoch timestamp in milliseconds at the time the metrics are to be reported.  The formula looks like this

```java
long offset = (nowMillis / rotationMillis) % aggregatingPeriodMillis
//nowMillis: current time in milliseconds since Jan 1 1970
//rotationMillis: This is how often you want the offset to change (default is 20,000 which equates to every 20 seconds)
//aggregatingPeriodMillis: How large of reporting buckets you are using (default is 60,000 which is 1 minute)
```

So back to the original problem as long as a consumer is not more than 2 weeks behind processing events the counts for producing and consuming will eventually match up exactly.

Requirements:  This does require that the metrics solution can handle millisecond granularity and can handle reporting data in the past.

**Example**
For this example we will use the default 1 min buckets.  We will use the following table as an illustration of what happens, the left column is the offset (offset from the minute in seconds:milliseconds) that is used when reporting data.

While the TimestampCounter is gathering timestamps before reporting it receives the following timestamps:
 * 03:15:01:1000
 * 03:15:25:0000
 * 03:15:36:2000

All three timestamps are added to a counter under the 3:15 bucket (the seconds and milliseconds are truncated off).  Now let's say that the TimestampCounter reports metrics at Friday, October 30, 2020 8:46:29 PM (this is 1604090789000 in millis since epoch), this time is used in the above algorithm to calculate the offset and it comes up with 44539 (44 sec: 539 milli).  When the metric is reported is sends single data point with a value of 3 and a timestamp of Friday, October 30, 2020 03:15:**44:539** (timestamp of bucket with calculated offset).  I'll leave off the full date for brevity from now on.

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|44:539| 3 | | | |

One minute later the counter has received the following timestamps:
 * 03:15:53:100
 * 03:16:32:000
 * 03:16:52:321
 * 03:17:21:230

This time the offset is calculated to be 44:542 because it is one minute later and the algorithm would increment it by one every 20 sec.  The counter would report 3 data points:

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|44:539| 3 |   |   |   |
|44:542| 1 | 2 | 1 |   |

Notice that for the 03:15 bucket the previous metric was not overwritten because the reported timestamp was changed ever so slightly.

Let's do one more round, now we get these timestamps:
 * 03:15:26:100
 * 03:16:42:200
 * 03:18:00:100
 * 03:18:03:555

This time reporting the offset is calculated to be 44:542 and again report 3 data points:
  * 03:15:44:545 - 1
  * 03:16:44:545 - 1
  * 03:18:44:545 - 2

The data in the timeseries database will be:

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|44:539| 3 |   |   |   |
|44:542| 1 | 2 | 1 |   |
|44:545| 1 | 1 |   | 2 | 

Now when I query the data and sum up over a minute (aligning on the minute) I will get this
 * 03:15 - 5
 * 03:16 - 3
 * 03:17 - 1
 * 03:19 - 2

Going back to my original problem I could report one metric for the producer and one metric for the consumer and if both are using the TimestampCounter my totals for each minute will eventually be the same and I can verify that everything that went in came out.