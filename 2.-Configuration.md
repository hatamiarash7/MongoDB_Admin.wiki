MongoDB Admin will listen on `localhost` and  port: `1234` by default. This can be overwritten by adding a config file in `/config/app.json`. For example:

```
{
    "app": {
        "host": "10.0.0.1",
        "port": 4321,
        "password": "password",
        "context": "dbApp"
    }
}
```

> Note: Any changes to the config file requires a restart of the application

The config file (optional) options are:

|Option|Env-variable|Definition|
|--- |--- |--- |
|`host`|`HOST`|The IP address  `mongo-admin`  will listen on|
|`port`|`PORT`|The Port `mongo-admin` will listen on|
|`password`|`PASSWORD`|An application level password to add simply authentication|
|`context`|`CONTEXT`|Setting a `context` of "dbApp" is like changing the base URL of the app and will mean the app will listen on `http://10.0.0.1:4321/dbApp`. Ommiting a context will mean the application will listen on root. Eg: `http://10.0.0.1:4321`. This setting can be useful when running `mongo-admin` behind Nginx etc.|
|`monitoring`|`MONITORING`|Whether to run monitoring at regular intervals. Defaults to true or on|

### Setting a context path

Setting a `context` of "dbApp" is like changing the base URL of the app and will mean the app will listen on `http://10.0.0.1:4321/dbApp`. Ommiting a context will mean the application will listen on
root. Eg: `http://10.0.0.1:4321`. This setting can be useful when running `mongo-admin` behind Nginx etc.

An example Nginx server block. Note the `location /dbApp {` and `proxy_pass http://10.0.0.1:4321/dbApp;` lines match
the `context` set in the `/config/app.json` file.

```
server {
    listen 80;

    server_name mydomain.com www.mydomain.com;

    location /dbApp {
        proxy_pass http://10.0.0.1:4321/dbApp;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Authentication

By default `mongo-admin` is not password protected. You can add password authentication by adding a `password` value to the `/config/app.json` file
(See the Configuration section). Once added you will need to restart `mongo-admin` and all routes will be protected until the correct password is added. You
will then be authenticated for the life of the session (60 mins by default) or if the "Logout" link is clicked.