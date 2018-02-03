# Introduction

The Address Extractot API is used to submit documents that will be processed to extract the Address. 

The API is built using RESTful endpoints and standard HTTP verbs.

Response codes are used to indicate the status of the message and any error codes.
JSON is returned on all our API responses, including errors, with a consistent structure for all messages.
All API requests must be made over HTTPS. Calls made over plain HTTP will fail.

**Note: You must subscribe the mailinglist to use the API.**




# Using the API.

## ENDPOINT

The UploadFile method accepts Multi-Part HTTP POST

**POST** http://mailaddressextractor-dev.eu-west-1.elasticbeanstalk.com/api/AddressExtractor/UploadFile

## **Headers:**

`Content-Type: multipart/form-data; `

## Upload a file

Once you upload the documene you want to exract the Address from the API will process it and return the JSON response:

[
    {
        "postcode": "SW6 2LT",
        "postcode_inward": "2LT",
        "postcode_outward": "SW6",
        "post_town": "LONDON",
        "dependant_locality": "",
        "double_dependant_locality": "",
        "thoroughfare": "Lillie Road",
        "dependant_thoroughfare": "My Estate",
        "building_number": "",
        "building_name": "A Block",
        "sub_building_name": "Flat 100",
        "po_box": "",
        "department_name": "",
        "organisation_name": "",
        "udprn": 23838575,
        "umprn": "",
        "postcode_type": "S",
        "su_organisation_indicator": "",
        "delivery_point_suffix": "2U",
        "line_1": "Flat 100",
        "line_2": "A Block",
        "line_3": "My Estate, Lillie Road",
        "premise": "Flat 100, A Block",
        "longitude": -0.2014565981066075,
        "latitude": 51.4845645689086255,
        "eastings": 525001,
        "northings": 177837,
        "country": "England",
        "traditional_county": "Greater London",
        "administrative_county": "",
        "postal_county": "London",
        "county": "London",
        "district": "Hammersmith and Fulham",
        "ward": "Fulham Broadway"
    }
]


you can provide an extra parameter on the Query string if you want to disable the Address Validation / Formatting features.
In this case the API will returs just the Text as it appears on the document (OCR only)

Sample responde (OCR only)

`{`
  `"id": "7568415-123123-123123",`
  `"created_at": "2014-05-23 13:50:33Z",`
  `"href": "/v2/applicants/1030303-123123-123123/documents/7568415-123123-123123",`
  `"download_href": "/v2/applicants/1030303-123123-123123/documents/7568415-123123-123123/download",`
  `"file_name": "localfile.png",`
  `"file_type": "png",`
  `"file_size": 282870,`
  `"type": "passport",`
  `"side": null`
`}`



