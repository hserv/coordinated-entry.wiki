# Function: 
Implement a web service which matches clients to housing services according to a predefined algorithm, and returns matches to authorized requestors (using existing HSLynk Authorization service).  The web service also enables historical data element retrieval and editing.  

## Functional Requirements
* All functionality must be exposed via an API posted at [Housing Match API Site](https://api.hslynk.com/?urls.primaryName=Housing%20Match%20Service%20Api) 
* All API calls must be authenticated via HSLynk's existing OAuth service with normal HSLynk user accounts
* Housing Match Service should be a new role set up within HSLynk's user service 
* Work off the https://github.com/servinglynk/hmis-lynk-open-source/tree/feature-multi-schema
 

## Algorithm
* references the unmatched clients’ VI-SPDAT scores to determine matches 
assessment age and location prioritizations
* methods to allow for user overrides of automated matches
* community defined local priorities to determine suitable projects the client is eligible.

#### Matching Flowchart
![](https://github.com/hserv/coordinated-entry/blob/master/housing-matching/docs/high-level-documents/matching-flowchart.png)

## Tracking
* tracks matched clients and units
* tracks rejections (from manual override of automated matching)
* email notifications - uses HSLynk’s existing notification service for this functionality - for matches and rejections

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

