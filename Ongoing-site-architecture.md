# Forest Service Permit Architecture
## Diagram

![An ongoing System Diagram of the Online Permitting System. It features an angular front end and node.js api for the public facing website hosted on cloud.gov. The public facing site connects to a SUDS middlelayer service, Pay.gov, login.gov and USDA eAuth through RESTful connections.](https://github.com/18F/fs-online-permitting/blob/master/imgs/ePermit%20ongoing%20site%20architecture%20-%20aug%202017.png)

## Public-facing Site
The public-facing platform is a combination of an AngularJS frontend and a Node.js backend server. This combination will be served on cloud.gov.

### Special use intake module
The intake module composes several components within the public-facing site. It will route users to a particular application form, allow them to fill it out, and submit it and accompanying files to available back end services, including the USFS Natural Resource Manager Special Use Data System (SUDS) via the Middlelayer API

At this point, the intake module will support non-commercial group use applications and temporary outfitter and guide permit applications. It will not support the authorization or the issuance of the permit.

It will not support payment for permit fees.

### Christmas tree module (forthcoming)
Christmas tree permit sales will be an additional module within the public-facing site. It will allow users to purchase and print a Christmas Tree tag. It will leverage a connection with the  Pay.gov to process the payment. It will not handle processing or payment disbursement directly.

### Authentication
The public-facing site will leverage two kinds single sign on authentication. The authentication is handled on the server using passport.js.

#### USDA eAuth
For Forest Service employees, the application will allow users to use USDA's implementation of CA 12.5.2 Siteminder: eAuth.

#### Login.gov
For end users that are members of the public, the application leverages the OpenID Connect Implementation of Login.gov.

### Payment processing (forthcoming)
The public-facing site will connect to the U.S. Treasury Department's Pay.gov through an XML-based RESTful post request. This request will direct users to a payment form. Upon payment form submission, users will be redirected back to the public-facing site.

Pay.gov will pass along payment information to the USFS POSS Central Office application. POSS Central Office will relay the payment information to FMMI for disbursement to the forests.

## Connection to NRM SUDS
The public-facing site connects to NRM SUDS through RESTful API services. The public-facing site directly interfaces with the Middlelayer API to simplify requests and store fields and files not currently held by SUDS. In the future, these services will be migrated to connect to a RESTful API service maintained by the redesigned NRM SUDS.

### SUDS Middlelayer API
To process incoming applications to SUDS, the Middlelayer API is a standalone router based on Node.js. It leverages a PostgreSQL database and an Amazon S3 storage service managed through cloud.gov to store fields and files not currently stored in SUDS, but needed for FS Special Use Administrators to make a determination on whether to accept an application.

The Middleylayer API receives incoming requests via an RESTful API from the public-facing site and saves some fields to its database, and files to its storage service. It modifies some of the fields (primarily through concatenation) and posts those and other fields to the SUDS Basic API through a series of requests.

In order to post an application to the SUDS Basic API, the Middleylayer API must:
* query to see if there an existing contact for the name on the application in SUDS,
* handle the creation of a contact, if no contact is found (by creating a contact, an organization, an address, and a phone number),
* submit the application,
* and return the status of the application back to the public-facing site.

### SUDS Basic API
This is a RESTful API directly from NRM SUDS. It uses the Spring MVC to interact with the underlying SUDS Oracle database. For development purposes, this API modifies a partitioned schema within NRM SUDS.
