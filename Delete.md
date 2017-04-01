### Initialize `CurlRequest`:
```php
use wmateam\curling;

$url = 'https://httpbin.org/delete';

$curl = new curling\CurlRequest($url);
```
### Fetch response:
```php
$params = ['foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk'];
$response = $curl->delete($params);
```

--------
## For example
```php
use wmateam\curling;

$url = 'https://httpbin.org/delete';

$curl = new curling\CurlRequest($url);

$params = ['foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk'];

$response = $curl->delete($params);// $response is instance of CurlResponse  (src/CurlResponse.php)
```