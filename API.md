# API Documentation Table of Contents
1. [[General API Notes|API-V2#general-api-notes]]
1. [[Agencies|API#groups]]

# General Api Notes

## Format of URL

    <base_url>/api/v1/<object>/<method>


# Groups

## 1. View Group

### Description
View group details and the details of the last test from the group.

### Url
    GET api/v1/group/<id>

### Request Body

The request body should be empty.

### Response Body
If successful, will return a success message and a session hash with authentication token. For example:

```
{
    "status": "success",
    "data": {
        "message": "User Signed Up Successfully",
        "session": {
            "email": "test_user_10@camsys.com",
            "authentication_token": "AuEBdhuvC4VxPDFDnSp2"
        }
    }
}
```

