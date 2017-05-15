# Forest Service Permit Architecture
## Public Facing Site
The public facing platform is a combination of an Angular Js frontend and a Node.Js back end server. This will be served on cloud.gov. The initial platform will be built to collect incoming applications for special use permits, we are calling this the Special Use intake module.

### Authentication
The frontend site will leverage two kinds of SAML authentication. It will use RESTful interfaces to connect to login.gov for public authentication and USDA eAuth for authentication for Forest Service Employees. 

## Payment processing (forthcoming)
The public website will connect to the US Treasury Pay.gov through an XML based RESTful post. This will direct users to a payment form. Upon submission of payment the users will be directed back to the online permit application.

Pay.gov will pass along payment information and transaction settlements to the USFS POSS Central Office Application. POSS Central office will relay the payment information to FMMI for disbursement to the forests.

### Special Use Intake Module
The intake module are several components within the public facing site. It will route users to a particular application, allow them to fill out and application form, and submit the information and accompanying files to the available back end services including the USFS Natural Resource Manager Special Use Data System (SUDS) via the `Middlelayer API.`

At this  point in time, the intake module will support noncommericial group use permit and temporary outfitter and guide permit applications. It will not support the authorization or the issuance of the permit. 

It will not support payment for permit fees.

### Christmas Tree Module (Forthcoming)
This will be an additional module within the public facing site. It will allow users to purchase and print a Christmas Tree tag. It will leverage a connection with the USTreasury Pay.gov to process the payment. It will not handle processing or payment disbursement directly.

## Connection to NRM SUDS
The public facing site connects to the NRM SUDS through RESTful API services. The public facing site directly interfaces with a Middlelayer API to simplify requests and store fields and files not currently held by SUDS. In the future, these services will be migrated to connect to a RESTful API service maintained by the redesigned NRM SUDS.

### SUDS Middlelayer API
To process incoming applications to SUDS, the Middlelayer API is a standalone router based on node.js. It leverages a postGres database and an amazon s3 storage service managed through cloud.gov to store fields and files not currently stored in SUDS, but needed for FS Special Use administrators to make a determination on whether an authorization should be made. 

The middlelayer receives via an RESTful API incoming requests from the Public website and saves some fields to its database, and files to its storage service. It modifies some of the fields (primarily through concatenation) posts those and other fields from the public facing request to the Basic SUDS API through a series of requests.

In order to post an application to the basic API, the middlelayer must handle some internal logic to:
* query to see if there an existing contact in SUDS
* handle the creation of a contact if no contact is found, (by creating a contact, an organization, an address, and a phone number)
* submit the application
* and return the status of the application back to the public facing site. 
 
### SUDS Basic API
This is an RESTful api directly from the NRM SUDS. It uses the Spring MVC to interact with the underlying Oracle database of SUDS. For development purposes this API modified a partitioned schema within the development environment.

