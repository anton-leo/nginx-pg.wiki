## NGINX Playground

 

### 1.  Add location based config and return a 404. Any content that ends with "css, jpg, jpeg, js, json, png, mp4, pdf” should return a 404 with curl.

### 2.  Log below fields in access log.

 

Time

Nginx Version

Remote Address

Request ID

Status

Body Bytes Sent

User Agent

Proxy Protocol Address

Server Name

Upstream address

Request Time

Upstream Connect Time

Upstream Header Time

Upstream Response Time

Request URI

Upstream Status

SSL Session reused

X-Forwarded-For

 

### 3. Add HTTP security headers at NGINX only if header value is not set in response from the upstream. Default is set to

none and only set in case nothing is returned from the upstream.

HTTP Headers Value

Strict-Transport-Security max-age=31536000; includeSubDomains

X-Content-Type-Options nosniff

X-XSS-Protection 1; mode=block

X-Frame-Options DENY

Content-Security-Policy frame-ancestors 'none'

Access-Control-Allow-Credentials TRUE
