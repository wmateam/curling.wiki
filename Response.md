`CurlResponse` contain all response data and information.

for example, use simple get request:
```php
use wmateam\curling;

$url = 'https://httpbin.org/get';

$curl = new curling\CurlRequest($url);
$response = $curl->get();// $response is instance of CurlResponse  (src/CurlResponse.php)
```
### getHeader() : string
return response header.
```php
$responseHeader = $response->getHeader();
```
---
### getBody() : string
return response body.
```php
$responseBody = $response->getBody();
```
---
### getUrl() : string
return request url.
```php
$requestUrl = $response->getUrl();
```
---
### getContentType() : string
return response content-type.
```php
$responseContentType = $response->getContentType();
```
---
### getStatusCode() : integer
return response status code.
```php
$responseStatusCode = $response->getStatusCode();
```
---
### getHeaderSize() : integer
return response headr size.
```php
$responseHeaderSize = $response->getHeaderSize();
```
---
### getRequestSize() : integer
return request size.
```php
$requestSize = $response->getRequestSize();
```
---
### getFileTime() : integer
return file time.
```php
$fileTime = $response->getFileTime();
```
---
### getSslVerifyResult() : integer
return ssl verification result.
```php
$sslVerifyResult = $response->getSslVerifyData();
```
---
### getRedirectCount() : integer
return response redirect count.
```php
$redirectCount = $response->getRedirectCount();
```
---
### getRequestTime() : double
return request time.
```php
$requestTime = $response->getRequestTime();
```
---
### getSizeUpload() : double
return upload size.
```php
$uploadSize = $response->getUploadSize();
```
---
### getSizeDownload() : double
return download size.
```php
$downloadSize = $response->getDownloadSize();
```
---

### getSpeedDownload() : double
return download speed.
```php
$speedDownload = $response->getSpeedDownload();
```
---


### getSpeedUpload() : double
return upload speed.
```php
$speedUpload = $response->getSpeedUpload();
```
---

### getRedirectUrl() : string
return redirect url.
```php
$redirectUrl = $response->getRedirectUrl();
```
---