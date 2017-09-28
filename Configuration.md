Installing this package will put a configuration file `.collectors_config` in your home directory. In this file, you can configure various aspects of your environment:
- `APP_ID_FILE`: Where your app's ID is stored in plain text.
- `APP_SECRET_FILE`: Where your app's secret key is stored in plain text.
- `ACCESS_TOKEN_FILE`: Where your API access token is stored in plain text.

If any of the above aren't configured properly, you will be prompted to enter your identifiers every time the package needs them to send a request to the relevant API. Note that the Facebook Graph API requests your access token every time you send a request.

You can also specify:
- `USER_AGENT`: The user agent string to include in API requests. User agent strings aren't included when sending requests to the Facebook Graph API.
- `LOGGING_DIR`: Log files will be stored here.