#Functional Requirements
* stores surveys, keeping track of survey owner, and whether the survey is locked or open to editing, and the list of questions associated with the survey.
* stores survey responses
* All functionality must be exposed via an API posted at [Survey Service Anypoint API Site](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/58607/versions/60915) 
* All API calls must be authenticated via HMISLynk's existing OAuth service with normal HMISLynk user accounts
* Survey service should be a new role set up within HMISLynk's user service 
* Locking and Copying of questions and surveys [discussion on slack](https://github.com/hserv/coordinated-entry/wiki/custom-survey-service---locking-and-copying-discussion)

# Technical Implications of Survey Web Service Component
* database schema changes
* web service implementation
* use existing auth service and role based access controls
* calls to existing client matching web service
* API publishing on AnyPoint for app developers to reference
* Testing 
* Documentation
* Deployment

ER Diagram - [link to editable doc](https://docs.google.com/drawings/d/130Q3oiHictswZ4jDfS8p3nOqLkn66Cr2kM0UatDWIp8)

![](https://github.com/hserv/coordinated-entry/blob/master/survey/docs/ERMaster_Survey_update7.png)

original file [here](https://github.com/hserv/coordinated-entry/blob/master/survey/docs/ERMaster_Survey_update7.png)

