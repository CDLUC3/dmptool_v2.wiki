## Basics

The DMPTool Restful API allows client software to retrieve a subset of DMPTool data by making HTTP requests to transfer JSON-encapsulated response data.

Note: The DMPTool team is currently gathering use cases and requirements to offer a more robust API to meet our users needs.  Please feel free to submit your API needs to the [DMPTool Github Issue Tracker](https://github.com/CDLUC3/dmptool/issues?labels=API+use+cases&page=1&state=open) or comment on the existing use cases.

## Invoking the API

DMPTool2 API is accessible by any tool that is capable of making HTTP requests and receiving HTTP responses.  As such, the API can be invoked from either the command line or from the browser, as well as client software applications.

For command line requests, you can use cURL. cURL is a tool for transferring data with URL syntax using the HTTP protocol. We provide cURL commands in this guide as examples. You can download cURL software if needed. The URLs in the examples can also be used in a browser.

For the browser, simply type the URL in the address bar to submit the request.

## Authentication
Some API requests require authentication by a user. In order to provide this functionality for all users, including those using Shibboleth for authentication, we provide a method to generate a "token" to include in the URL. Users will find a button labeled "Generate New Token" at the bottom of the "My Profile" page. Copy the token for use in the API calls requiring authentication by substituting the token for the string "token_number" in the appropriate examples.

## API Requests & Responses
Here is the current list of commands with responses (some responses are abbreviated for this guide):

### For a list of Institutions and Contact Email
```
$ curl https://dmptool.org/api/v1/institutions
```
Successful responses to this request return an array containing zero or more instances of the institution resource

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**

```json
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
{
id: 5,
full_name: "University of Illinois at Urbana-Champaign",
contact_email: "researchdata@library.illinois.edu"
},
{ ... shortened for brevity ... }
]
```

***

### For a specific institution and contact email 
```
$ curl https://dmptool.org/api/v1/institutions/:id
```
replace ":id" with the id of the institution  _(default :id = 0)_

Successful responses to this request return a specific instance of an institution resource

**Request example**

$ curl https://dmptool.org/api/v1/institutions/2

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**

```json
{
id: 2,
full_name: "University of Virginia",
contact_email: "dmconsult@virginia.edu"
}
```

***

### For a specific institution and plans count
```
$ curl https://dmptool.org/api/v1/institutions_plans_count/:id 
```
replace ":id" with the id of the institution  _(default :id = 0)_

Successful responses to this request return a specific instance of an institution resource along with a count of the DMPs that this specific institution has created

**Request example**

$ curl https://dmptool.org/api/v1/institutions_plans_count/2 

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**

```json
{
id: 2,
full_name: "University of Virginia",
plans_count: 289
}
```

***

### For a list of institutions and plans count

**Request**
```
$ curl https://dmptool.org/api/v1/institutions_plans_count
```
Successful responses to this request return an array containing zero or more instances of the institution resource along with a count of the DMPs that each institution has created

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**

```json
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
{.... output shortened for brevity … }
]
```

***

### For a specific institution and institutional administrators count
```
$ curl https://dmptool.org/api/v1/institutions_admins_count/:id 
```
replace ":id" with the id of the institution  _(default :id = 0)_

Successful responses to this request return a specific instance of an institution resource along with a count of the users which have institutional administrator roles assigned to them.

**Request example**:
$ curl https://dmptool.org/api/v1/institutions_admins_count/2 

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**

```json
{
id: 2,
full_name: "University of Virginia",
admins: 1
}
```

***

### For a list of institutions and institutional administrators count

**Request**
```
$ curl https://dmptool.org/api/v1/institutions_admins_count
```
Successful responses to this request return an array containing zero or more instances of the institution resource, along with a count of the users which have institutional administrator roles assigned to them.

**Response**
Status: 200 OK

**Headers**
Content-Type: application/json; charset=utf-8

**Response Body**
```json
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
```
***
### For a list of plans (This api request requires authentication.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/plans
```
replace "token_number" with the token set in the "My Profile" page.

***

### For a specific plan (This api request requires authentication.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/plans/:id
```
replace ":id" with the id of the plan  
replace "token_number" with the token set in the "My Profile" page.

***

### For a list of plans with all related attributes (This api request requires authentication.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/plans_full
```
replace "token_number" with the token set in the "My Profile" page.

***

### For a specific plan with all related attributes (This api request requires authentication.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/plans_full/:id
```
replace ":id" with the id of the plan  
replace "token_number" with the token set in the "My Profile" page.

***

### For a list of users (This api request requires authentication by an Institutional Administrator or by a DMP Administrator.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/users
```
replace "token_number" with the token set in the "My Profile" page.

***

### For a specific user (This api request requires authentication by an Institutional Administrator or by a DMP Administrator.)
```
$ curl -H  "Authorization: Token token=token_number" https://dmptool.org/api/v1/users/:id
```
replace ":id" with the id of the user  
replace "token_number" with the token set in the "My Profile" page.

***