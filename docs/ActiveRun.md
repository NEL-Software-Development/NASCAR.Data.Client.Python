# ActiveRun

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**elapsed_time** | **int** | Elapsed timing value in milliseconds; null when unavailable. | [optional] 
**elapsed_time_context** | **str** | Clock represented by elapsed_time: race, session, or unavailable. | [optional] 
**last_updated** | **datetime** | Timestamp of the newest source record included in this response. | [optional] 
**data_age_seconds** | **int** | Age of the newest source record in seconds at response generation. | [optional] 
**is_stale** | **bool** | Whether the source data is older than two minutes at response generation. | [optional] 
**race_id** | **int** | Associated race identifier | [optional] 
**history_race_id** | **int** | Historical race identifier | [optional] [default to -1]
**name** | **str** | The name of the run | [optional] 
**timing_run_id** | **int** | The unique identifier for the run from the timing system | [optional] 
**run_id** | **int** | The API Run identifier | [optional] 
**start_time** | **datetime** | Scheduled start time | [optional] 
**run_state** | [**RunState**](RunState.md) |  | [optional] 
**run_type** | [**RunType**](RunType.md) |  | [optional] 
**duration** | **int** | The scheduled duration of the run in seconds | [optional] 
**flag_state** | **str** | Current flag state (Green, Yellow, Red, Checkered, White, Stop, NoActiveFlag, Warm, Invalid) | [optional] 
**flags** | [**list[Flag]**](Flag.md) | Flags associated with this run | [optional] 
**entries** | [**list[RunEntry]**](RunEntry.md) | Run entries (vehicles and drivers participating in this run) | [optional] 
**results** | [**list[RunResult]**](RunResult.md) | Current results for this run | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

