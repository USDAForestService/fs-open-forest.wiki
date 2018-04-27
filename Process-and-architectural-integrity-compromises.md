Throughout the building of the ePermit project we have sacrificed a few best practices for time, feasibility and cost. This list is meant to highlight where processes or architectural choices may increase technical debt or lessen the ideal project outcomes.

The items with <s>strikethrough</s> have been resolved.

# BASIC API (API from SUDS to middlelayer api)
* **Having 2 APIs to broker the requests from ePermits to SUDS**: One API would be better, but the API provided directly off of NRM would have provided a poor developer experience, so we decided to leverage a middelayer broker to simplify the developer experience, in an effort to use the strangler pattern. 

* **Basic API without automated tests**: The API build in the NRM SUDS Legacy environment to receive ePermits Legacy requests does not have tests. NRM coding practices have led to a reliance on manual testing as well as code both getting lost with updates to the development environment. (NRM periodically copies the production environment back to dev).

* **Multiple requests to create an application**: To leverage the Basic API to create an application it requires 4 separate POST requests. Can be resolved with SUDS redesign, but requires coordination.

* **Middlelayer Schema configuration**: The middlelayer leverages 2 separate schemas to handle and process requests. One schema governs the fields and expected values in the interaction between the middlelayer and the ePermit Server, and one to handle the interaction between the middlelayer and the NRM SUDS Legacy Basic API.

* **Performance hits by routing through controlled networks**: While we're not totally sure if we are routing our requests directly through a DMZ/ESB, we have to exit both the NRM network as well as the NITC UTN network for the connection from the middlelayer and the cloud.gov environment. 

# Middlelayer 
* **File Storage**: Both the middlelayer and the ePermits server leverage an AWS s3 bucket for Temporary Outfitter required and optional files needed as part of the application. The system currently will send the application files when an application is sent to SUDS, storing it in the middlelayer, as SUDS legacy does not support file submissions. This feature is intended to prepare for the SUDS redesign which will support file submissions via API.

* **Lack of build support during intake development**

# User Research/Stakeholders
* Initial engagement was with regional coordinators rather than business owners 
* Not fundamentally changing business process (deferring to another FS group)

# Finances/ Pay.gov
* <s>Reconciliation with POSS Back Office</s>
* <s>Disbursement back to forest</s>
* <s>Single static IP - for pay.gov purposes</s>

VDC (If we host there)
* <s>Build logs not available to contractors outside FS vpn</s>
* <s>NITC hardware</s>
* <s>Authentication with reverse proxy might not be portable to other environments</s>


# General
<s>Authentication with reverse proxy might not be api friendly</s>