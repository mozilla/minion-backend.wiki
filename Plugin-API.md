The idea of this page is to brainstorm a standard Plugin API structure. 

## Authentication

Plan:  Expose as many options as possible and have user to indicate the type of authentication. Users generally pick the options needed for a particular authentication (we should document the required and optional options for each authentication method for each plugin).


ZAP allows the followings:
* username
* password
* relam
* Enable (I believe this enables authentication module)
* Hide Password (not sure if this only applies to the GUI, or actually allows ZAP to hide password from logging as well)
* session (basically add relevant session token names and values)

Skipfish allows the followings:
* auth_form
* auth_user
* auth_pass
* auth_verify_url
* auth_user_field
* auth_pass_field
* auth_form_target (specify the url where the form should be submitted to)
* -C (cookie)
* -X (url blacklisted)
* -A (basic auth  user:pass)


[:yeukhon] A basic API for authentication might be

``` python
{ 
  'auth': {
      'type': 'basic_auth' / 'cookie' / 'session'
      ....
  }
}
```

The idea is pass whichever authentication method the plugin supports, and pass this to the plugin, and have the plugin converts this JSON into the correct key:value and format.

And we can keep a record of the type of authentication was used, minus sensitive information such as password and even cookie. We can **probably** allow minion to keep cookie and session as artifact as long as we can secure our authorization and data protection, right?

We might want to add a method to our plugin class? 

## Configuration Examples

### Basic Auth

```
{ "target": "http://some.site.tld",
  "auth": { "type": "basic",
            "username": "bob",
            "password": "secret",
            "realm": "Secret Realm" } }
```
### Form Based

```
{ "target": "http://some.site.tld",
  "auth": { "type": "form",
            "action": "http://some.site.tld/login",
            "method": "POST",
            "encoding": "application/x-www-form-urlencoded",
            "fields": { "username": "bob",
                        "password": "secret" } }
```

### Persona

```
{ "target": "http://some.site.tld",
  "auth": { "type": "persona",
            "username": "bob@site.tld",
            "password": "secret" } }
```
