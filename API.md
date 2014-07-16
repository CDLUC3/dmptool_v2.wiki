## Basics

The DMPTool Restful API allows client software to retrieve a subset of DMPTool data by making HTTP requests to transfer JSON-encapsulated response data.

Note: The DMPTool team is currently gathering use cases and requirements to offer a more robust API to meet our users need.  Please feel free to submit your API needs to the [DMPTool Github Issue Tracker](https://github.com/CDLUC3/dmptool/issues?labels=API+use+cases&page=1&state=open) or comment on the existing use cases.

## Invoking the API

DMPTool2 API is accessible by any tool that is capable of making HTTP requests and receiving HTTP responses.  As such, the API can be invoked from either the command line or from the browser as well as client software.

For command line requests, you can use the curl command.  [cURL](http://curl.haxx.se/) is a tool for transfering data with URL syntax using, in our case, the HTTP protocol.  We use cURL calls in this guide so that you can try them yourself. You can [download cURL software](http://curl.haxx.se/download.html) if needed.

For the browser, simply type the URL in the address bar to submit the request.

## Authentication
Currently none of the API calls require authentication.  All responses contain public data in the DMPTool system.  As we expand upon the API, authentication will be required to obtain secure data.

## API Requests & Responses
Here is the current list of commands with responses (some responses are abbreviated for this guide):

### For a list of Institutions and Contact Email
$ curl [https://dmptool.org/api/v1/institutions](https://dmptool.org/api/v1/institutions) (for a list of institutions and contact email )

[
{
id: 0,
full_name: "Non partner institution",
contact_email: "uc3@ucop.edu"
},
{
id: 2,
full_name: "University of Virginia",
contact_email: "dmconsult@virginia.edu"
},
{
id: 3,
full_name: "University of California, San Diego",
contact_email: "Research-Data-Curation@ucsd.edu"
},
{
id: 4,
full_name: "Smithsonian Institution",
contact_email: "OCIO-DMP@si.edu"
},
[.... output shortened for brevity … ]

{
id: 140,
full_name: "Louisiana State University",
contact_email: ""
},
{
id: 141,
full_name: "Alfred P. Sloan Foundation",
contact_email: "perry.willett@ucop.edu"
}
]


### For a specific institution and contact email 

$ curl https://dmptool.org/api/v1/institutions/:id - _(default :id = 0)_
(replace ":id" with the id of the institution)

Request example:
$ curl https://dmptool.org/api/v1/institutions/2
Response:
{
id: 2,
full_name: "University of Virginia",
contact_email: "dmconsult@virginia.edu"
}



For a specific institution and plans count

$ curl https://dmptool.org/api/v1/institutions_plans_count/:id 
replace ":id" with the id of the institution

Request example:
$ curl https://dmptool.org/api/v1/institutions_plans_count/2 
Response:
{
id: 2,
full_name: "University of Virginia",
plans_count: 289
}

For a list of institutions and plans count

Request:
$ curl https://dmptool.org/api/v1/institutions_plans_count
Response:
[
{
id: 0,
full_name: "Non partner institution",
plans_count: 2458
},
{
id: 2,
full_name: "University of Virginia",
plans_count: 289
},
{
id: 3,
full_name: "University of California, San Diego",
plans_count: 130
},
{
id: 4,
full_name: "Smithsonian Institution",
plans_count: 54
},
[.... output shortened for brevity … ]
]


For a specific institution and institutional administrators count

$ curl https://dmptool.org/api/v1/institutions_admins_count/:id 
replace ":id" with the id of the institution

Request example:
$ curl https://dmptool.org/api/v1/institutions_admins_count/2 
Response:
{
id: 2,
full_name: "University of Virginia",
admins: 1
}

For a list of institutions and institutional administrators count

Request:
$ curl https://dmptool.org/api/v1/institutions_admins_count
Response:
[
{
id: 0,
full_name: "Non partner institution",
admins: 5
},
{
id: 2,
full_name: "University of Virginia",
admins: 1
},
{
id: 3,
full_name: "University of California, San Diego",
admins: 2
},
{
id: 4,
full_name: "Smithsonian Institution",
admins: 3
}, 
[.... output shortened for brevity … ]
]
