This wiki is to describe how the TimestampCounter works.

**The Problem:**  This was originally written to solve a problem with an event system.  We wanted to make sure consumers received all the messages that were produced into a topic.  Just counting the events doesn't work as the consumer may read the events at some time after they were produced so your producer and consumer metrics will always be a bit off.

**The Solution:**  The solution is to add a timestamp to each event as it is produced and a metric is sent.  The consumer does the same.  The trick is that the metric is sent using a timestamp based on the timestamp in the event.  The problem is overwriting previous metrics so each time a count is reported the timestamp is altered slightly.

**How It Works:**  Every timestamp that is reported goes through the following process
1. The timestamp is truncated to the minute.
1. The timestamp is used as a bucket that contains a count for all timestamps in that same minute that are reported.
1. Counts for all the various timestamp are collected and then reported.
1. When reported the current timestamp is used to compute an offset for the bucket timestamp.  The offset is some amount of milliseconds that is less that 60,000 so the reported time still falls within the minute of the bucket time.

**The Offset Calculation:**  The offset calculation is configurable but by default the offset will change every 20 sec, so as long as you don't report metrics more frequent than 20 sec it will not overwrite a previous timestamp for about 2 weeks.

So back to the original problem as long as a consumer is not more than 2 weeks behind processing events the counts for producing and consuming will eventually match up exactly.

Requirements:  This does require that the metrics solution can handle millisecond granularity and can handle reporting data in the past.

**Example**
For this example we will use the default 1 min buckets.  We will use the following table as an illustration of what happens, the left column is the offset (offset from the minute in seconds:milliseconds) that is used when reporting data.

While the TimestampCounter is gathering timestamps before reporting it receives the following timestamps:
 * 03:15:01:1000
 * 03:15:25:0000
 * 03:15:36:2000

All three timestamps are added to a counter under the 3:15 bucket (the seconds and milliseconds are truncated off).  Now lets say that the TimestampCounter reports metrics at 04:01:46:1000 (about 45 min after the timestamps), this time is used in an algorithm to calculate the offset and it comes up with 12:1234 (12 sec: 1234 milli).  When the metric is reported is sends a value of 3 with a timestamp of 03:15:12:1234 (timestamp of bucket with calculated offset)

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|12:1234| 3 | | | |

One minute later the counter has received the following timestamps:
 * 03:15:53:1000
 * 03:16:32:0000
 * 03:16:52:3021
 * 03:17:21:2030

This time the offset is calculated to be 12:1238 and the data reported will look like this:

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|12:1234| 3 |   |   |   |
|12:1238| 1 | 2 | 1 |   |

Notice that for the 03:15 bucket the previous metric was not overwritten because the reported timestamp was changed ever so slightly.

Lets do one more round, now we get these timestamps:
 * 03:15:26:1000
 * 03:16:42:2000
 * 03:18:00:1000
 * 03:18:03:5555

This time reporting the offset is calculated to be 12:1242

|Offset|03:15|03:16|03:17|03:18|
|------|-----|-----|-----|-----|
|12:1234| 3 |   |   |   |
|12:1238| 1 | 2 | 1 |   |
|12:1242| 1 | 1 |   | 2 | 

Now when I query the data and sum up over a minute (aligning on the minute) I will get this
 * 03:15 - 5
 * 03:16 - 3
 * 03:17 - 1
 * 03:19 - 2

Going back to my original problem I could report one metric for the producer and one metric for the consumer and if both are using the TimestampCounter my totals for each minute will eventually be the same and I can verify that everything that went in came out.