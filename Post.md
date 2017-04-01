### Initialize `CurlRequest`:
```php
use wmateam\curling;

$url = 'https://httpbin.org/post';

$curl = new curling\CurlRequest($url);
```
### Fetch response:
```php
$params = ['foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk'];
$response = $curl->post($params);
```
--------
## For example
```php
use wmateam\curling;

$url = 'https://httpbin.org/post';

$curl = new curling\CurlRequest($url);

$params = ['foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk'];

$response = $curl->post($params);// $response is instance of CurlResponse  (src/CurlResponse.php)
```