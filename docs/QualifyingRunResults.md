# QualifyingRunResults

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**elapsed_time** | **int** | Elapsed timing value in milliseconds; null when unavailable. | [optional] 
**elapsed_time_context** | **str** | Clock represented by elapsed_time: race, session, or unavailable. | [optional] 
**last_updated** | **datetime** | Timestamp of the newest source record included in this response. | [optional] 
**data_age_seconds** | **int** | Age of the newest source record in seconds at response generation. | [optional] 
**is_stale** | **bool** | Whether the source data is older than two minutes at response generation. | [optional] 
**run_name** | **str** | Run name | [optional] 
**run_state** | **str** | Run state:  (Inactive, Active, Completed) | [optional] 
**flag_state** | **str** | Flag state:  (Green, Yellow, Red, Checkered, White, Stop, NoActiveFlag, Warm, Invalid) | [optional] 
**round** | **int** | Qualifying round: 0-3 | [optional] 
**group** | **str** | Qualifying group: A, B, (empty) | [optional] 
**time_limit** | **int** | Time limit (in seconds) for the round | [optional] 
**results** | [**list[QualifyingResult]**](QualifyingResult.md) | Qualifying results | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

