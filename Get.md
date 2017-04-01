### Initialize `CurlRequest`:
```php
use wmateam\curling;

$url = 'https://httpbin.org/get';

$curl = new curling\CurlRequest($url);
```
### Fetch response:
```php
$response = $curl->get();
```
--------
## For example
```php
use wmateam\curling;

$url = 'https://httpbin.org/get';

$curl = new curling\CurlRequest($url);
$response = $curl->get();// $response is instance of CurlResponse  (src/CurlResponse.php)
```
---
## Extra:

* [Response methods](https://github.com/wmateam/curling/wiki/Response)
* [Add Header, QueryString, Authorization & etc.](https://github.com/wmateam/curling/wiki)
