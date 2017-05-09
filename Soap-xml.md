### Initialize `CurlRequest`:
```php
use wmateam\curling;

$url = '{{SOAP_END_POINT}}';

$curl = new curling\CurlRequest($url);
```
### Post as `X_WWW_FROM_URLENCODED` and Fetch response:
```php
$soapBody = <<<SOPA
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
<soapenv:Header>
    <RequestSOAPHeader>
    </RequestSOAPHeader>
</soapenv:Header>
<soapenv:Body>
</soapenv:Body>
</soapenv:Envelope>
SOPA;

$curl->setHeader('content-type: application/soap+xml; charset=utf-8');
$response = $curl->post($soapBody, CurlRequest::RAW_DATA);
```

--------
## For example
```php

use wmateam\curling;

$url = '{{SOAP_END_POINT}}';

$curl = new curling\CurlRequest($url);

$soapBody = <<<SOPA
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
<soapenv:Header>
    <RequestSOAPHeader>
    </RequestSOAPHeader>
</soapenv:Header>
<soapenv:Body>
</soapenv:Body>
</soapenv:Envelope>
SOPA;

$curl->setHeader('content-type: application/soap+xml; charset=utf-8');
$response = $curl->post($soapBody, CurlRequest::RAW_DATA);// $response is instance of CurlResponse  (src/CurlResponse.php)
```