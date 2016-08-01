## Overview

This compaction strategy was introduced to improve read performance when dealing with a time series workload. That's done by compacting together sstables that belong to the same time window. The strategy also looks for fully expired sstables to reduce the amount of disk space used.

Example of schema to time series:

`
CREATE TABLE record (
   id text,
   time timestamp,
   event text,
   PRIMARY KEY (id,event_time)
);
`

Data is inserted as follow:

`
INSERT INTO record(id,event_time,event) VALUES ('ID1','2016-08-01 07:01:00','event');
INSERT INTO record(id,event_time,event) VALUES ('ID1','2016-08-01 07:02:00','event');
`

For the strategy to work properly, the time field (i.e. clustering key) has to correlate well with the insertion time.
Otherwise, compacted sstable could contain data that belongs to different timespans, and read performance
wouldn't be optimal.

User could ask for data using a clustering filter, look:

`
SELECT * FROM record
WHERE id='ID1'
AND time > '2016-07-01 07:01:00'
AND time < '2016-08-01 07:01:30';
`

## Internals
The strategy starts by grouping together sstables that belong to the same timespan. Newer sstables will belong to a group with shorter timespan, whereas older sstables will belong to a group with larger timespan. In simpler words, the group in which a sstable belongs correlates to its age.

After the strategy created groups with respective timespans, it will choose the group with the shortest
timespan as the candidate for compaction. It will also include fully expired sstables as mentioned earlier.

## How to use the strategy

You can start using the strategy for your column family using the following CQL statement:

`
ALTER TABLE <table> WITH compaction = {'class': 'DateTieredCompactionStrategy', 'timestamp_resolution':'<resolution>', 'base_time_seconds':'3600', 'max_sstable_age_days':'365'};
`

**Let's look at some of the options used above:**

**timestamp_resolution** is the resolution used by the timestamp of sstables. Older clients may use **MILLISECONDS**, but CQL uses **MICROSECONDS**.

**base_time_seconds** will be used a base to defining timespans. Its resolution is seconds. If 3600 is used, it means that strategy will compact sstables written in last hour together. If there are no sstables in last hour, the strategy will try to compact sstables written in last base_time_seconds * 4 seconds, and so on.

**max_sstable_age_days** is the maximum age of a sstable to be compacted. It will only be purged by compaction if it's fully expired.