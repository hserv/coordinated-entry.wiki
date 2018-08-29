*You can create surveys which contain a given HUD HMIS Data Standard's questions (v2017, v2016, etc., see [versions](https://github.com/hmis-interop/logical-model/wiki/HMIS-Data-Standard-Versions)).*

### Fetch HUD HMIS questions
* GET HMIS/HUD Questions using version specific HMIS APIs.  Here is an API Call example:

  ``[paste example here]``

### Copy HUD HMIS version specific questions over to a new or existing custom question group
* Question group(s) can be created using the following API (Example):

  ``[paste example here]``

* Add the HUD HMIS question to the question group using the following API (Example):

  ``[paste example here]``

### Get survey responses to HUD HMIS questions
* Now that HUD HMIS questions are part of survey schema, you can access both HUD questions and custom survey questions in the same way using the following API (Example):

  ``[paste example here]``

### Update responses in HUD HMIS schema (necessary for canned HUD HMIS reports to work)
1) Use the question's specific *updateURITemplate* to also add the response to the HMIS version specific schema.  This will validate the response, and store the response in a place from which HMIS reports can be generated.  API call example: 

    ``[paste example here]``

2) The *updateURITemplate* will be maintained for each HUD question of type dropdown. Responses should be submitted using the *updateURITemplate*. Please note that this *updateURITemplate* is only a reference API that needs to be invoked to update the response. You need to map the exact request body from the API documentation that is relevant to the *updateURITemplate*.

### Access the HUD and Survey Schema Data from the Big Data Warehouse

#### HUD HMIS Schema Data
*Arriving 8/31/2018*: The HMIS responses separately stored in the HMIS version specific schemas (v2017, v2016, etc.) will be available via the Data Warehouse also and used for canned HUD HMIS report generation, but not as JSON documents; just as tabular response codes, with the HMIS questions and picklist enumeration response values also available in separate tables in the same schema. 

#### Survey Schema Data
The HMIS questions and responses in the Survey Tool will be available via the Data Warehouse (Hive), along with the custom questions and responses.
     *Arriving 8/31/2018*: You will see a question table which represents a survey question and in addition to it, you would see hud_question_2017 and hud_question_2016 etc representing questions belong to different schema years.