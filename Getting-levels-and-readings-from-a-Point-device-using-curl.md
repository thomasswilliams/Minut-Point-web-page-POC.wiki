You need an access token to get any data from the Point REST API. See [[Get an access token/key using curl]].

    curl -k -s -X 'GET' \
    -H 'Authorization: Bearer YOUR_ACCESS_TOKEN_VALUE' \
    'https://api.minut.com/draft1/timelines/me?start_at=2016-01-01T00%3A00%3A00Z'

    curl -k -s -X 'GET' \
    -H 'Authorization: Bearer YOUR_ACCESS_TOKEN_VALUE' \
    'https://api.minut.com/draft1/devices/YOUR_DEVICE_IDENTIFIER/temperature?start_at=2016-01-01T00%3A00%3A00Z'


Times are in ISO format with no timezone (UTC) and end with a "Z"; colons (":") are encoded as `%3A`.

Once you have the long access token string, you can call Point REST APIs - see https://api.minut.com/draft1/docs. The URLS I used to return data to graph take the form of:
* `/draft1` (API version) 
* `/devices`  
* `/YOUR_DEVICE_IDENTIFIER` (identifier, in this case for device)
* `/sound_avg_levels` or `/temperature` or `/humidity` (type of data requested)

