# nascar_data_client.TracksApi

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**track_details_get**](TracksApi.md#track_details_get) | **GET** /track-details | Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.
[**tracks_get**](TracksApi.md#tracks_get) | **GET** /tracks | Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.
[**tracks_temp_get**](TracksApi.md#tracks_temp_get) | **GET** /tracks/temp | Retrieves track surface temperature readings from trackside sensors.

# **track_details_get**
> TrackDetails track_details_get(track_id=track_id)

Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.

### Example
```python
from __future__ import print_function
import time
import nascar_data_client
from nascar_data_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = nascar_data_client.TracksApi(nascar_data_client.ApiClient(configuration))
track_id = 56 # int | The unique identifier of the track. (optional)

try:
    # Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.
    api_response = api_instance.track_details_get(track_id=track_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling TracksApi->track_details_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **track_id** | **int**| The unique identifier of the track. | [optional] 

### Return type

[**TrackDetails**](TrackDetails.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tracks_get**
> list[Track] tracks_get()

Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.

### Example
```python
from __future__ import print_function
import time
import nascar_data_client
from nascar_data_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = nascar_data_client.TracksApi(nascar_data_client.ApiClient(configuration))

try:
    # Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.
    api_response = api_instance.tracks_get()
    pprint(api_response)
except ApiException as e:
    print("Exception when calling TracksApi->tracks_get: %s\n" % e)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**list[Track]**](Track.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **tracks_temp_get**
> list[TrackTemp] tracks_temp_get(race_id=race_id)

Retrieves track surface temperature readings from trackside sensors.

### Example
```python
from __future__ import print_function
import time
import nascar_data_client
from nascar_data_client.rest import ApiException
from pprint import pprint


# create an instance of the API class
api_instance = nascar_data_client.TracksApi(nascar_data_client.ApiClient(configuration))
race_id = 56 # int | Unique race identifier. If not provided, the most current reading for each sensor will be returned. (optional)

try:
    # Retrieves track surface temperature readings from trackside sensors.
    api_response = api_instance.tracks_temp_get(race_id=race_id)
    pprint(api_response)
except ApiException as e:
    print("Exception when calling TracksApi->tracks_temp_get: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **race_id** | **int**| Unique race identifier. If not provided, the most current reading for each sensor will be returned. | [optional] 

### Return type

[**list[TrackTemp]**](TrackTemp.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

