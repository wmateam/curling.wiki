### Initialize `CurlRequest`:
```php
use wmateam\curling;

$url = 'https://httpbin.org/post';

$curl = new curling\CurlRequest($url);
```
### Post as `X_WWW_FROM_URLENCODED` and Fetch response:
```php
$params = ['foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk'];
$response = $curl->post($params);
```

### Post Raw data and Fetch response:
```php
$jsonParams = '{"array":[{"cow":"milk"}],"baz":"boom","foo":"bar"}';
$response = $curl->post($jsonParams, CurlRequest::RAW_DATA);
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