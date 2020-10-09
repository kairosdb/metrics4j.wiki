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
