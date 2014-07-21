# REST Interface
The Links Discovery module provides a RESTful interface. It offers the following services:

* Create a new links discovery job. It must provide the identifier of the job that will be created, and the identifier is supposed to be a valid integer.
    + method: POST
    + URL: http://\<host\>:\<port\>/links-discovery/job
    + parameters sent inside a form (APPLICATION_FORM_URLENCODED): jobid=\<job Identifier\>


* Get a links discovery job state/info. It must provide the identifier of the job that will be created, and the identifier is supposed to be a valid integer.
    + method: GET
    + URL: http://\<host\>:\<port\>/links-discovery/job/\<job Identifier\>



The service, according with REST procedures,

must be invoked using POST method.
must provide the identifier of the job that will be created
the identifier is supposed to be a valid integer.
http://:/links-discovery/jobs/