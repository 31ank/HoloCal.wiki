# API Documentation
### URL:
https://holocal.tv/api<br>
All calls will return data in JSON format.
## API calls for streams:<br>
/streams.php?

paramter|value|description|required
---|---|---|---
week|this|Returns all streams for the current week|yes
week|next|not implemented yet|no
week|last|not implemented yet|no
timezone|-01:00|Returns all streams in timezone GMT-01:00|no
timezone|\01:00|Returns all streams in timezone GMT+01:00 ("+" got replaced with backslash "\\" because you cannot use "+" in URL as value)|no

Example:<br>
https://holocal.tv/api/streams.php?week=this&timezone=\03:00<br>
This will return all streams for this week in the timezone GMT+03:00

### How the data will look:
The example will return a array with following "streamEntries" - Objects:
parameter|description
---|---
member|Name of the vtuber
streamName|Name of the stream
streamDate|Date and time of the stream
streamURL|not implemented -> Currently the same as channelURL
channelURL|URL to the channel of the vtuber