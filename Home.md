Welcome to the coordinated-entry wiki!

A Coordinated Entry System (CES) is a HUD/housing specific initiative, in this context, which matches people looking for housing, with available housing in their community. This project is adding an open source CES to an existing 

This specific Coordinated Entry System CES is implemented as three separate microservices running within the [HMISLynk data warehouse system](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki).

The CES does not provide a user interface, but it provides CES data via APIs to apps which provide a user interface.  Currently, the [CTA HOME App](http://ctagroup.org/home-app-2/) is the only such app.

The three separate microservices are:

[Housing Inventory Service](Housing-inventory-service) - Stores and serves housing inventory data.

[Housing Matching Service](housing-matching-service) - Matches clients to housing projects using assessment scores from custom client intake surveys.

[Custom Survey Service](custom-survey-service) - Enables the design and storage of custom client intake surveys.  This can be used to create scoreable client intake assessments.

