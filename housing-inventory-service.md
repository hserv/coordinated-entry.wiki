# Function
A web service that stores, retrieves, and enables editing of current and historical housing unit inventory.
Unit level housing inventory is required, so that the proper per-unit capacity is matched to the correct household size.  For each unit, we will store:
* housing unit uuid
* project uuid (which indicates project type)
* address
* number of beds (actual)
* number of beds (max)
* unit vacancy (boolean)
* unit in service (boolean)
* reservations 
* client assessment id (VI-SPDAT)
* client id
* metadata
* family/single/unit (boolean 
* notes
* metadata

#Technical Implications of Housing Inventory Storage Component
* database schema changes to add per unit tracking (aggregate already exists)
* web service implementation
* use existing auth service, role based access controls, HMIS APIs, and notification microservices
* API publishing on AnyPoint for app developers to reference
* Testing 
* Documentation

![](https://docs.google.com/drawings/d/139jz1KuboHkR2IBx-rwsjWEOWCNUBDFISKbg-d0HIwc/pub?w=960&h=600)
