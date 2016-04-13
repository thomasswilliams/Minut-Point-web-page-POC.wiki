    curl -i -s -k  -X 'GET' \
    'https://api.minut.com/draft1/auth/token?client_id=c33c3776f220cd90&grant_type=password&password=YOUR_PASSWORD5&username=YOUR_USERNAME'
* `client_id` is as posted in API docs
* user name is an e-mail address
* e-mail addresses have the "@" symbol encoded as `%40` in the query string above 

Response is in JSON and contains the `user_id` and a long `access_token` which must be passed as “Bearer” authorisation HTTP header for subsequent API requests:
* [[Getting levels and readings from a Point device using curl]]