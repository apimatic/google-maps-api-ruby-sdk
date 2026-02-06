
# Getting Started with Google Maps Platform

## Introduction

API Specification for Google Maps Platform

## Install the Package

Install the gem from the command line:

```bash
gem install google-maps-api-sdk -v 1.0.0
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'google-maps-api-sdk', '1.0.0'
```

For additional gem details, see the [RubyGems page for the google-maps-api-sdk gem](https://rubygems.org/gems/google-maps-api-sdk/versions/1.0.0).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'google_maps_platform'
include GoogleMapsPlatform
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/google_maps_platform
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 30** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| custom_query_authentication_credentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The credential object for Custom Query Parameter |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ruby
require 'google_maps_platform'
include GoogleMapsPlatform

client = Client.new(
  custom_query_authentication_credentials: CustomQueryAuthenticationCredentials.new(
    key: 'key'
  ),
  environment: Environment::PRODUCTION,
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

### Environment-Based Client Initialization

```ruby
require 'google_maps_platform'
include GoogleMapsPlatform

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| ENVIRONMENT2 | - |
| ENVIRONMENT3 | - |

## Authorization

This API uses the following authentication schemes.

* [`ApiKeyAuth (Custom Query Parameter)`](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Geolocation API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/geolocation-api.md)
* [Directions API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/directions-api.md)
* [Elevation API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/elevation-api.md)
* [Geocoding API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/geocoding-api.md)
* [Time Zone API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/time-zone-api.md)
* [Roads API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/roads-api.md)
* [Distance Matrix API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/distance-matrix-api.md)
* [Places API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/places-api.md)
* [Street View API](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/controllers/street-view-api.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/http-response.md)
* [HttpRequest](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/apimatic/google-maps-api-ruby-sdk/tree/1.0.0/doc/date-time-helper.md)

