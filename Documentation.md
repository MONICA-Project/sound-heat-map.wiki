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

1. The OGC SensorThing instance at `GOST_URL` is queried for the `@iot.id` of the ObservedProperty with name `CPBLZeq` using a GET request to `GOST_URL/ObservedProperties?$filter=equals(name, 'CPBLZeq')`. These are the sound level meter measurements in third octave bands with Z-weighting.
2. Using this `@iot.id`, all Datastreams that report this property and their ids are found with a GET request to `GOST_URL/ObservedProperties({@iot.id})/Datastreams?$filter=FILTER_MICS`.

This step is repeated every `UPDATE_DATASTREAMS_PERIODE` seconds to update the list of sound-level-meter datastreams.

#### 3. Subscribing to the relevant MQTT topics

The module connects to the MQTT broker via the address received in step 1. For each sound-level-meter datastream found in step 2 the module

1. checks if the positions of the sensor is inside the sound heat map area specified by `POLYGON_AREA`, if so
2. subscribes to the corresponding MQTT topic `MQTT_BROKER_PREFIX/Datastream({@iot.id})/Observations`

 






