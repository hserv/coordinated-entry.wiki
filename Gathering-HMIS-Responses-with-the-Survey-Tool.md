You can create surveys which contain a given HMIS Data Standard's questions (v2017, v2016, etc., see [versions](https://github.com/hmis-interop/logical-model/wiki/HMIS-Data-Standard-Versions) ).

# Steps
1) Copy HMIS version specific questions over to a new or existing custom question group. API call example:
1) Put that question into a survey.  API call example:
1) Collect the user's response after presenting the user the HMIS question and Picklist values obtained in the first step. Use the previous API call's response to call the UpdateURITemplate .  API call example:
1) Use the question's specific UpdateURITemplate to also add the response to the HMIS version specific schema.  This will validate the response, and store the response in a place from which HMIS reports can be generated.  API call example: 
1) The HMIS questions and responses in the Survey Tool will be available via the Data Warehouse (Hive), along with the custom questions and responses.
1) The HMIS responses separately stored in the HMIS version specific schemas (v2017, v2016, etc.) will be available via the Data Warehouse also and used for canned HUD HMIS report generation, but not as JSON documents; just as tabular response codes, with the HMIS questions and picklist enumeration response values also available in separate tables in the same schema. 

