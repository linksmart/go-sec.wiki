The [go-sec](https://github.com/linksmart/go-sec) authentication package offers token-based and basic authentication for HTTP APIs of web services.

This can be chained with rule-based authorization for additional access control; see [Authorization](https://github.com/linksmart/go-sec/wiki/Authorization).

### Supported identity providers
Identity providers are OAuth 2.0 / OpenID Connect servers.
 * `keycloak`: [Keycloak](http://www.keycloak.org)
   - [Keycloak Authentication Instructions](https://github.com/linksmart/go-sec/wiki/Keycloak-Authentication)


## Token-Based Authentication
In token-based authentication, the user follows an **OAuth 2.0 Grant Type** (e.g. Client Credentials, Resource Owner Password Credentials) depending on the application to obtains a token from the identity provider. The token is passed to the web service on each request. The web service then validates the given token to grant access.

The token is typically a JSON Web Token (JWT), issued and signed by the identity provider. The token is verified locally by the web service using the public key of the issuer, or by invoking issuer's introspection endpoint.

### Authenticated Request
The token is sent in the Authorization request header field using the [Bearer](https://tools.ietf.org/html/draft-ietf-oauth-v2-bearer-23#section-2.1) method. For example:
```
GET /rc/resources HTTP/1.1
Host: localhost
Authorization: Bearer QXV0aGVudGljYXRpb25Ub2tlbg==
```

## Basic Authentication
In Basic Authentication, the user sends its credentials to the web service on each request. The Service exchanges the credentials with the identity provider using **OAuth 2.0 Resource Owner Password Credentials Grant** to get a token. It then validates the issued token to grant access.

Basic Authentication should only be used if the requests are encrypted (i.e using HTTPS), and if the user fully trusts the web service.

### Authenticated Request
The credentials (base64 encoded username:password) is sent in the Authorization request header field using the [Basic](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side) method. For example:

```
GET /rc/resources HTTPS/1.1
Host: localhost
Authorization: Basic dXNlcjEyMzpnVVJQNzQ=
```