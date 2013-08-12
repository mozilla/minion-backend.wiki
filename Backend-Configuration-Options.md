To configure the backend, we can have this set of options:

backend.json

``` python
{
    "api": {
        "url": "http://127.0.0.1:8383"
    },
    "celery": {
        "broker": "amqp://guest@127.0.0.1:5672//",
        "backend": "amqp"
    },
    "mongodb": {
        "host": "127.0.0.1",
        "port": 27017
    },
    "email": {
        "host": "127.0.0.1",
        "port": 25,
        "max_time_allowed": 604800,
        "admin_email": None,
        "admin_email_name": None
    },
    "plugins": [
        "minion.plugins.ssl.SSLPlugin",
        "minion.plugins.zap_plugin.ZAPPlugin"
    ]
}
```

frontend.json

```python
{
    "mongodb": {
        "host": "127.0.0.1",
        "port": 27017
    }
}
```

## YAML vs JSON

In general, for user, it is easier if we let them use YAML. We can then convert YAML to JSON. Actually, YAML is a superset of JSON, there is no conversion loss. What we gain is readability and easy configuration.

backend.json

```python
mongodb: 
  host: 127.0.0.1
  port: 27017

api:
  url: http://127.0.0.1:8383

celery:
  broker: amqp://guest@127.0.0.1:5672//
  backend: amqp

mongodb: 
 host: 127.0.0.1
 port: 27017

email:
 host: 127.0.0.1
 port: 25
 max_time_allowed: 604800
 admin_email: ""
 admin_email_name: ""

plugins:
 - minion.plugins.ssl.SSLPlugin
 - minion.plugins.zap_plugin.ZAPPlugin
```

frontend.json

```python
mongodb: 
 host: 127.0.0.1
 port: 27017
```