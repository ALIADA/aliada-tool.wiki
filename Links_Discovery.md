# REST Interface
The Links Discovery module provides a RESTful interface. It offers the following services:

* Create a new links discovery job. It must provide the identifier of the job that will be created, and the identifier is supposed to be a valid integer.
    + method: POST
    + URL: http://\<host\>:\<port\>/links-discovery/job
    + parameters sent inside a form (APPLICATION_FORM_URLENCODED): jobid=\<job identifier\>


* Get a links discovery job state/info. It must provide the identifier of the job that will be created, and the identifier is supposed to be a valid integer.
    + method: GET
    + URL: http://\<host\>:\<port\>/links-discovery/job/\<job identifier\>

Once the Links Discovery module receives any of these service invocations, it reads the input parameters of the job from table `aliada`.`linksdiscovery_job_instances` of a relational DDBB. The parameters to connect to this DDBB are obtained from the "context.xml" file of the Links Discovery module.
The service will return an XML or Json structure with the following information:

`{
"subjobs":[
    {"endDate":"2014-07-09T10:22:49","id":1,"name":"LIDO_DBpedia","numLinks":1,"startDate":"2014-07-09T10:22:15","status":"finished"},
    {"endDate":"2014-07-09T10:33:27","id":2,"name":"LIDO_Geonames","numLinks":1,"startDate":"2014-07-09T10:33:21","status":"finished"}
    ]
 
,"endDate":"2014-07-09T10:33:43","id":1,"numLinks":2,"startDate":"2014-07-10T10:33:08","status":"finished"}`


