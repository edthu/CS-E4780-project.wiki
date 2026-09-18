# Data ingestion
* Should we push data to Kafka in stream of batches? Looking at the parsed data, there are consequtive rows with equal values that could be combined into a batch. E.g.:
`{"symbol":"OPN.FR","securityType":"E","price":23.9,"timestamp":"2021-11-08T09:00:00.029"}`
`{"symbol":"ALAGO.FR","securityType":"E","price":4.59,"timestamp":"2021-11-08T09:00:00.077"}`
`{"symbol":"ALAGO.FR","securityType":"E","price":4.59,"timestamp":"2021-11-08T09:00:00.077"}`
`{"symbol":"ALAGO.FR","securityType":"E","price":4.59,"timestamp":"2021-11-08T09:00:00.077"}`
`{"symbol":"ALVMG.FR","securityType":"E","price":0.1227,"timestamp":"2021-11-08T09:00:00.082"}`
`{"symbol":"ALVMG.FR","securityType":"E","price":0.1227,"timestamp":"2021-11-08T09:00:00.082"}`
`{"symbol":"ALVMG.FR","securityType":"E","price":0.1227,"timestamp":"2021-11-08T09:00:00.082"}`
`{"symbol":"ALVMG.FR","securityType":"E","price":0.1227,"timestamp":"2021-11-08T09:00:00.082"}`
`{"symbol":"ALVMG.FR","securityType":"E","price":0.1227,"timestamp":"2021-11-08T09:00:00.082"}`

* Or actually, could we calculate the EMA correclty with only distinct values, so that we store only one row for each combination of values?

# Kafka

# Data processing

# UI
