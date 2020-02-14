# Welcome to the coordinated-entry wiki  ![](https://licensebuttons.net/l/by-sa/3.0/88x31.png)

[![Join the chat at https://gitter.im/hserv/coordinated-entry](https://badges.gitter.im/hserv/coordinated-entry.svg)](https://gitter.im/hserv/coordinated-entry?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

In this context, a Coordinated Entry System (CES) is a Dept. of Housing and Urban Development/housing specific initiative, matching people looking for housing, with available housing in their community. This project is adding an open source CES to an existing open source Homeless Management Information System, named [HSLynk](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki).

This specific Coordinated Entry System CES is implemented as three separate microservices running within the [HSLynk data warehouse system](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki).

The CES does not provide any user interface, but it provides CES data via APIs to apps which provide a user interface.  Currently, the [CTA HOME App](http://ctagroup.org/home-app-2/) is the only such app.

The three separate microservices are:

[Housing Inventory Service](Housing-inventory-service) - Stores and serves housing inventory data.

[Housing Matching Service](https://github.com/hserv/coordinated-entry/wiki/Monterey-housing-matching-service) - Matches clients to housing projects using assessment scores from custom client intake surveys.

[Custom Survey Service](custom-survey-service) - Enables the design and storage of custom client intake surveys.  This can be used to create scoreable client intake assessments.

![](https://docs.google.com/drawings/d/1fpd_ab8jSZb-u9KcHz0Q-tLD0SdhFZhkyFusqsPmYeI/pub?w=2880&h=2880)

[link to editable diagram](https://docs.google.com/drawings/d/1fpd_ab8jSZb-u9KcHz0Q-tLD0SdhFZhkyFusqsPmYeI/edit?usp=sharing)

Content in this wiki is released under Attribution-ShareAlike 4.0 International (CC BY-SA 4.0): https://creativecommons.org/licenses/by-sa/4.0/