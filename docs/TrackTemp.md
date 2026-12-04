# TrackTemp

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**race_id** | **int** | Requested race identifier for race-filtered queries; otherwise the most recently  attributed race. A shared reading can be associated with multiple races.  0 when the reading could not be attributed to a race  (e.g. a live reading taken while no race is currently active). | [optional] 
**track_id** | **int** | Associated track identifier, resolved from the race when available. 0 when the reading  could not be attributed to a race (e.g. a live reading taken while no race is currently active). | [optional] 
**decoder_id** | **int** | Unique decoder identifier given to the decoder that received this reading | [optional] 
**trigger_id** | **int** | Unique track sensor identifier given to each track sensor | [optional] 
**name** | **str** | Name of the timeline/loop the sensor is assigned to, including surface location when known | [optional] 
**temperature_celsius** | **float** | Track sensor temperature, in Celsius | [optional] 
**temperature_fahrenheit** | **float** | Track sensor temperature, in Fahrenheit | [optional] 
**time_of_day** | **datetime** | Time of day the temperature was collected | [optional] 
**latitude** | **float** | Latitude of the decoder receiving data from the track sensor, in decimal degrees | [optional] 
**longitude** | **float** | Longitude of the decoder receiving data from the track sensor, in decimal degrees | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

