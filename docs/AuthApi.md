# gopad.AuthApi

All URIs are relative to *https://try.gopad.eu/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**show_auth_config**](AuthApi.md#show_auth_config) | **GET** /auth/config | Fetch how a client signs in at the identity provider


# **show_auth_config**
> AuthConfig show_auth_config()

Fetch how a client signs in at the identity provider

Public. Lists the OpenID Connect issuers a browser can sign in at and the public client id to use with the authorization code flow and PKCE. Gopad itself holds no sessions, the client sends the token it got from the issuer as bearer token.

### Example


```python
import gopad
from gopad.models.auth_config import AuthConfig
from gopad.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://try.gopad.eu/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = gopad.Configuration(
    host = "https://try.gopad.eu/api/v1"
)


# Enter a context with an instance of the API client
with gopad.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = gopad.AuthApi(api_client)

    try:
        # Fetch how a client signs in at the identity provider
        api_response = api_instance.show_auth_config()
        print("The response of AuthApi->show_auth_config:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthApi->show_auth_config: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**AuthConfig**](AuthConfig.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | How a client signs in at the identity provider |  -  |
**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

