# Function: 
Implement a web service which matches clients to housing services according to a predefined algorithm, and returns matches to authorized requestors (using existing HMISLynk Authorization service).  The web service also enables historical data element retrieval and editing.  

## Functional Requirements
* All functionality must be exposed via an API posted at [Housing Match Anypoint API Site](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/60339/versions/62798) 
* All API calls must be authenticated via HMISLynk's existing OAuth service with normal HMISLynk user accounts
* Housing Match Service should be a new role set up within HMISLynk's user service 
* Work off the https://github.com/servinglynk/hmis-lynk-open-source/tree/feature-multi-schema
 

## Algorithm
* references the unmatched clients’ VI-SPDAT scores to determine matches 
assessment age and location prioritizations
* methods to allow for user overrides of automated matches
* community defined local priorities to determine suitable projects the client is eligible.

#### Score Calculation Flowchart
![](https://github.com/hserv/coordinated-entry/blob/master/housing-matching/docs/HLD/score-calculation.png)

#### Matching Flowchart
![](https://github.com/hserv/coordinated-entry/blob/master/housing-matching/docs/HLD/matching-flowchart.png)

## Tracking
* tracks matched clients and units
* tracks rejections (from manual override of automated matching)
* email notifications - uses HMISLynk’s existing notification service for this functionality - for matches and rejections

# Technical Implications of Housing Matching Service Component
* database schema changes
 * web service implementation
 * use existing auth service and role based access controls
* various roles for overrides, reviews to be coordinated with HOME App developers
* API publishing on AnyPoint for app developers to reference
* Testing 
* Documentation
* Deployment

![](https://raw.githubusercontent.com/hserv/coordinated-entry/master/housing-matching/docs/erd_draft.PNG)

original image [here](https://github.com/hserv/coordinated-entry/blob/master/housing-matching/docs/erd_draft.PNG)
