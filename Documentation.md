The sound heat map module is initializing itself in the following steps (all-caps variables are configuration parameters set as [environment variables](https://github.com/MONICA-Project/sound-heat-map/wiki/Configuration-via-environment-variables)):

#### 1. Registration as a service with LinkSmart node

For each `weighting` in `WEIGHTINGS` the module sends a POST request to the OGC service catalogue at `CATALOGUE_URL/SearchOrCreateOGCDataStreamId` with the payload
```python
msg = {
	"externalId": f"SoundHeatMap/{SHM_ID}/{weighting}",
	"metadata": "SoundHeatMapGenerator",
	"sensorType": f"SoundHeatMap/L{weighting}eq",
	"unitOfMeasurement": f"Sound Heat Map with {weighting}-weighted values.",
	"fixedLatitude": 0,
	"fixedLongitude": 0,
}
```
This registers a separate sound-heat-map for each weighting function. The MQTT broker and the MQTT topic for each sound-heat-map datastream is taken from the response to these POST requests.

#### 2. Querying the OGC SensorThing server for available sound-level-meter datastreams

The OGC SensorThing instance at `GOST_URL` is queried for ObservedProperties with name `CPBLZeq` using a GET request to `GOST_URL/ObservedProperties?$filter=FILTER_MICS`






