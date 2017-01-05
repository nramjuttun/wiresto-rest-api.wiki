Welcome to the wiresto-rest-api wiki!

***

**Webservice design**

The REST service is built using RestEasy implementation of JAX-RS and is running on an Undertow embedded server.

Exception Mapper - translates java exceptions to appropriate HTTP response code.

Access Logging Filter - intercepts incoming client requests and stores HTTP context data such as (request parameters, username, response code)

DAO - provides interface to retrieve backend data

Service - talks to DAO to retrieve data and performs business logic

Resource - JAX-RS annotated class and method that provide the REST interface

AuditAdvice - AOP proxies to intercept method calls and capture statistics

**Logging**

SLF4J with Logback is used as logging framework.  Logs are available under **/var/log/wiresto-rest-api/** folder:

access.log - provides audit on HTTP requests made by client
error.log - provides audit on HTTP requests made by client that resulted in unexpected errors
application.log - general state/debug information on application
metric.log - provides audit for statistics such as method excution time

**IOC**

Spring 4 is used as IOC and bean management container.


