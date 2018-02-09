# API Documentation Table of Contents
1. [[General API Notes|API#general-api-notes]]
1. [[Groups|API#groups]]

# General Api Notes

## Format of URL

    <base_url>/api/v1/<object>/<method>


# Groups

## 1. View Group

### Description
View group details and the details of the latest test from the group.

### Url
    GET api/v1/groups/<id>

### Request Body

The request body should be empty.

### Response Body
If successful, will return a JSON representation of the group and the most recent test run from that group.

```
    {
        "id":10,
        "name":"My Baseline Gropu",
        "comment":"Group of expected results for integration testing.",
        "compare_type":"baseline",
        "latest_test":
            {
                "id":324,
                "percent_matched":1.0
            }
     }
```

## 2. Run Test for Group

### Description
Kick off another test for the Group. (The group's default test settings will be used.)

### Url
    POST api/v1/groups/<id>/run

### Request Body

The request body should be empty.

### Response Body
If successful, will return a JSON representation of the group and the result of the test that was requested. The most important attribute is the ```percent_matched```.  A percent matched of 1 means that all results matched their expected responses.

```
    {
        "id":10,
        "name":"My Baseline Gropu",
        "comment":"Group of expected results for integration testing.",
        "compare_type":"baseline",
        "latest_test":
            {
                "id":325,
                "percent_matched":1.0
            }
     }
```

