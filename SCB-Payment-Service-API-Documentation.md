# Get credentials

A user must contact the administrator and request a client ID and secret for his/her access.


# Acquire an access token

|API name|Login|
|---------|---------|
|Method|POST|
|URL|```{BASE_URL}/scb_payment/api/v1.0/login```|

|Request parameters|Data type|Required|Description|
|-------|-------------|-----------|-------------|
|Header|
|Content type| application/json|||
|Request body|
|client_id|String|Yes||
|client_secret|String|Yes||
|Response|
|access_token|String||