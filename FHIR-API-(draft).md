## Introduction
NOSH ChartingSystem has an FHIR-based RESTful API.  For more details about FHIR, [refer to this documentation](http://www.hl7.org/implement/standards/fhir/).  For authentication, a provider or patient can edit/access  electronic health data stored in your NOSH ChartingSystem instance if you have an HIEofOne single-sign-on account.  Authentication is performed via [OAuth 2.0] (http://oauth.net/2/) specifications.  Once authenticated successfully, a one-time access token (which expires after 2 hours) is returned via JSON as in this following example.
```json
{
    "token": "eyJhbGciOiJSUzI1NiJ9.eyJleHAiOjE0MTY0NDIxNDYsImF1ZCI6WyI3YjkzNzQ4Mi0zYjg5LTQ2MGQtOTE4Yy1hZDM3NGNkMDZlMDgiXSwiaXNzIjoiaHR0cDpcL1wvMTYyLjI0My4xMTEuMTg6ODA4MFwvb3BlbmlkLWNvbm5lY3Qtc2VydmVyLXdlYmFwcFwvIiwianRpIjoiOGEwNDBjMzItMjE0Zi00NWUxLTg0YWUtOTA3NDkyMjgzYW",
    "user": {
        "uid": "7902699be42c8a8e46fbbb4501726517e86b22c56a189f7625a6da49081b2451",
        "firstname": "Firstname",
        "lastname": "Lastname",
        "email": "email@email.com",
        "npi": "00000000000",
        "api_token": "eyJhbGciOiJSUzI1NiJ9.eyJleHAiOjE0MTY0NDIxNDYsImF1ZCI6WyI3YjkzNzQ4Mi0zYjg5LTQ2MGQtOTE4Yy1hZDM3NGNkMDZlMDgiXSwiaXNzIjoiaHR0cDpcL1wvMTYyLjI0My4xMTEuMTg6ODA4MFwvb3BlbmlkLWNvbm5lY3Qtc2VydmVyLXdlYmFwcFwvIiwianRpIjoiOGEwNDBjMzItMjE0Zi00NWUxLTg0YWUtOTA3NDkyMjgzYW"
    }
}
```
Save this token into your database and then you can use this token for subsequent API calls.

## URLs
URL operations are defined like this:

`https://<dns-of-server>/nosh/fhir/v1/<name-of-resource>/<id>`

Where `<name-of-resource>` refers to a resource [defined here] (http://www.hl7.org/implement/standards/fhir/resourcelist.html).

Furthermore, you will need to specify your HTTP header field (X-Auth-Token) with the value of the access token described previously.  If this is not specified, you will get this return JSON:

```json
{
    "error": true,
    "message": "Not authenticated",
    "code": 401
}
```