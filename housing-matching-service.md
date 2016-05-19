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




<TABLE FRAME=VOID CELLSPACING=0 COLS=6 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=121><COL WIDTH=88><COL WIDTH=332><COL WIDTH=509><COL WIDTH=361><COL WIDTH=361></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=121 HEIGHT=17 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>ENDPOINT</B></TD>
			<TD WIDTH=88 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>VERB</B></TD>
			<TD WIDTH=332 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>PURPOSE</B></TD>
			<TD WIDTH=509 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>REQUEST URL</B></TD>
			<TD WIDTH=361 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>REQUEST BODY</B></TD>
			<TD WIDTH=361 ALIGN=CENTER BGCOLOR="#CCCCCC"><B>RESPONSE</B></TD>
		</TR>
		<TR>
			<TD HEIGHT=34 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">POST</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Triggers score calculation</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Success &rarr; {&ldquo;triggered&rdquo;:&rdquo;Ok&rdquo;}<BR>Fail &rarr; {&ldquo;Failed&rdquo; : &ldquo;true&rdquo;}</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Returns all the scores</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=34 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Deletes all scores</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Success &rarr; {&ldquo;triggered&rdquo;:&rdquo;Ok&rdquo;}<BR>Fail &rarr; {&ldquo;Failed&rdquo; : &ldquo;true&rdquo;}</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores/client/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">returns score of client by id</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A>/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=34 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores/client/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">delete score of passed client by id</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A>/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Success &rarr; {&ldquo;triggered&rdquo;:&rdquo;Ok&rdquo;}<BR>Fail &rarr; {&ldquo;Failed&rdquo; : &ldquo;true&rdquo;}</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT BGCOLOR="#FFFFFF">/scores/client/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">PUT</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">updates score for a client</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/scores">http://52.39.100.189:9000/scores</A>/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{score:10}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=416 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">POST</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">[<BR>{<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11&quot;,<BR>      &quot;surveyScore&quot;: 100,<BR>      &quot;programType&quot;: null,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-19&quot;,<BR>      &quot;spdatLabel&quot;: &quot;youth&quot;<BR>   },<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13&quot;,<BR>      &quot;surveyScore&quot;: 100,<BR>      &quot;programType&quot;: null,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-19&quot;,<BR>      &quot;spdatLabel&quot;: &quot;youth&quot;<BR>   },<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12&quot;,<BR>      &quot;surveyScore&quot;: 150,<BR>      &quot;programType&quot;: &quot;RRH&quot;,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-21&quot;,<BR>      &quot;spdatLabel&quot;: &quot;family&quot;<BR>   }<BR>]</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;added&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=416 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Empty request</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">[<BR>{<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11&quot;,<BR>      &quot;surveyScore&quot;: 100,<BR>      &quot;programType&quot;: null,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-19&quot;,<BR>      &quot;spdatLabel&quot;: &quot;youth&quot;<BR>   },<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13&quot;,<BR>      &quot;surveyScore&quot;: 100,<BR>      &quot;programType&quot;: null,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-19&quot;,<BR>      &quot;spdatLabel&quot;: &quot;youth&quot;<BR>   },<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12&quot;,<BR>      &quot;surveyScore&quot;: 150,<BR>      &quot;programType&quot;: &quot;RRH&quot;,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-21&quot;,<BR>      &quot;spdatLabel&quot;: &quot;family&quot;<BR>   }<BR>]</TD>
		</TR>
		<TR>
			<TD HEIGHT=289 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">PUT</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Update client list. <BR>Will accept json having updated <BR>Details of one or more clients.</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">[<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13&quot;,<BR>       &quot;surveyScore&quot;: 10,<BR>      &quot;programType&quot;: &quot;RRH&quot;,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-11&quot;,<BR>      &quot;spdatLabel&quot;: &quot;youth&quot;<BR>   },<BR>      {<BR>      &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12&quot;,<BR>      &quot;surveyScore&quot;: 150,<BR>      &quot;programType&quot;: &quot;RRH&quot;,<BR>      &quot;matched&quot;: true,<BR>      &quot;surveyDate&quot;: &quot;2016-04-11&quot;,<BR>      &quot;spdatLabel&quot;: &quot;family&quot;<BR>   }<BR>]</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;updated&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=50 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Deletes the entire eligible-clients list.</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/eligible-clients</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;deleted&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=129 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">POST</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14">http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14&quot;,<BR>  &quot;surveyScore&quot;: 50,<BR>  &quot;category&quot;: &quot;RRH&quot;,<BR>  &quot;matched&quot;: true,<BR>  &quot;surveyDate&quot;: &quot;2016-04-22&quot;,<BR>  &quot;spdatLabel&quot;: &quot;family&quot;<BR>}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;added&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=129 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14">http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14&quot;,<BR>  &quot;surveyScore&quot;: 50,<BR>  &quot;category&quot;: &quot;RRH&quot;,<BR>  &quot;matched&quot;: true,<BR>  &quot;surveyDate&quot;: &quot;2016-04-22&quot;,<BR>  &quot;spdatLabel&quot;: &quot;family&quot;<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=129 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">PUT</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14">http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;clientId&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14&quot;,<BR>  &quot;surveyScore&quot;: 50,<BR>  &quot;category&quot;: &quot;RRH&quot;,<BR>  &quot;matched&quot;: true,<BR>  &quot;surveyDate&quot;: &quot;2016-04-22&quot;,<BR>  &quot;spdatLabel&quot;: &quot;family&quot;<BR>}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;updated&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=50 ALIGN=LEFT BGCOLOR="#FFFFFF">/eligible-clients/{id}</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14">http://52.39.100.189:9000/eligible-clients/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;deleted&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=34 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">POST</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Trigger auto-matching algorithms</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><A HREF="http://52.39.100.189:9000/matches">http://52.39.100.189:9000/matches</A></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Success &rarr; {&ldquo;triggered&rdquo;:&rdquo;Ok&rdquo;}<BR>Fail &rarr; {&ldquo;Failed&rdquo; : &ldquo;true&rdquo;}</TD>
		</TR>
		<TR>
			<TD HEIGHT=300 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Returns all matches of auto-housing match algorithm</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/matches</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><FONT FACE="Consolas" COLOR="#7D7D7D">{<BR>  &quot;matches&quot;: [<BR>    {<BR>      &quot;reservation_id&quot;: &quot;12345&quot;,<BR>      &quot;client_id&quot;: &quot;456788&quot;,<BR>      &quot;housing_unit_id&quot;: &quot;09876&quot;,<BR>      &quot;match_date&quot;: &quot;2016-10-10&quot;,<BR>      &quot;user_id&quot;: &quot;admin&quot;,<BR>      &quot;matchedStatus&quot;: &quot;true&quot;<BR>    },<BR>    {<BR>      &quot;reservation_id&quot;: &quot;123456&quot;,<BR>      &quot;client_id&quot;: &quot;4567886&quot;,<BR>      &quot;housing_unit_id&quot;: &quot;098766&quot;,<BR>      &quot;match_date&quot;: &quot;2016-10-11&quot;,<BR>      &quot;user_id&quot;: &quot;testuser&quot;,<BR>      &quot;matchedStatus&quot;: &quot;false&quot;<BR>    }<BR>  ]<BR>}</FONT></TD>
		</TR>
		<TR>
			<TD HEIGHT=50 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Delete all matches from database</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/matches</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;deleted&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=129 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches/client/{id</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">GET</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Returns match for particular clientId</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/matches/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF"><BR></TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;reservation_id&quot;: &quot;12345&quot;,<BR>  &quot;client_id&quot;: &quot;a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11&quot;,<BR>  &quot;housing_unit_id&quot;: &quot;09876&quot;,<BR>  &quot;match_date&quot;: &quot;2016-10-10&quot;,<BR>  &quot;user_id&quot;: &quot;admin&quot;,<BR>  &quot;matchedStatus&quot;: &quot;true&quot;<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=50 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches/client/{id</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">DELETE</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Delete match for particular clientId</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/matches/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;deleted&quot;: true<BR>}</TD>
		</TR>
		<TR>
			<TD HEIGHT=50 ALIGN=LEFT BGCOLOR="#FFFFFF">/matches/client/{id</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">PUT</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">Upodates match for particular clientId</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">http://52.39.100.189:9000/matches/a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">No Rest Body</TD>
			<TD ALIGN=LEFT BGCOLOR="#FFFFFF">{<BR>  &quot;updated&quot;: true<BR>}</TD>
		</TR>
	</TBODY>
</TABLE>
