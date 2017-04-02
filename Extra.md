for example, use simple get request:
```php
use wmateam\curling;

$url = 'https://httpbin.org/get';
     /**
     * Set header params
     * Set query string
     * Set Authorization
     * Set Proxy
     */
$curl = new curling\CurlRequest($url);
$response = $curl->get();// $response is instance of CurlResponse  (src/CurlResponse.php)
```
### Set Proxy
```php
$curl->setProxy($proxy, $username, $password);
```
### Set Authorization
```php
$curl->setAuthentication($username, $password);
```
### Set query string _(url/?key=value)_:
```php
$params = array('foo' => 'bar', 'baz' => 'boom', 'cow' => 'milk');
$curl->setQueryString($params);
```

### Set request header:
```php
$curl->setHeader('Content-Type:application/json');
$curl->setHeader('Cache-Control:no-cache');
```