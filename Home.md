# Architecture 

A common approach for developing web applications is to rely on traditional 3-tier monolithic models. 
Although it's simple, a monolithic strategy exhibits challenges. It's difficult to scale because the components are highly coupled, 
forcing the hosting environment to be scaled up usually by acquiring more expensive hardware. 
Changes in a single component requires the whole application to be retested and redeployed, 
which becomes even more evident with distributed teams working on the same project. 

The following architecture applies microservices concepts for the demands described in the requirements document. 

~~~~~~~~~~
          +----------+
          | Frontend |
          +----------+
                |
                | HTTP/REST
                V
    +---------------------+
    |     API Gateway     |
    +---------------------+
     |    |       |     |
     |    | AMQP  |     |
     |    V       V     |
     |  +-----------+   |
HTTP |  | Messaging |   | HTTP
REST |  |   Queue   |   | REST
     |  +-----------+   |
     |   |         |    |
     |   |  AMQP   |    |
     V   V         V    V
+---------+     +--------+
| Contact |     |  Page  |
+---------+     | Access |
     |          +--------+
     |              |
   +----+         +----+
   | DB |         | DB |
   +----+         +----+
~~~~~~~~~~

- Frontend: receives requests from the web presentation layer and invokes the API Gateway to interact with the system;
- API Gateway: single entry point for the frontend to access multiple services transparently;
- Contact: associates user identification and contact information (email);
- PageAccess: associates user identification and pages accessed;
- Messaging Queue: used for asynchronously storing data (contact information and pages tracked);

## Communication protocols 

The system adopts a hybrid approach for interprocessing communication. 
Asynchronous messaging is used in the workflows associated to tracking user activity: page access and contact registration. 
This strategy has a better support for overloading scenarios since the queue is able to deliver messages as there are consumers to handle them. 
This is specially convenient for load balancing requests to backend services. 

For the reports (list of contacts and pages being tracked), synchronous REST APIs are provided. 
That's because reports do not offer the same performance/scalability requirements as the other workflows. 

## Scalability 

The proposed design allows services to be individually scaled up or down. 
This is straightforward in platforms such as Docker Swarm, Kubernetes, etc. 

# Workflows

## Tracking pages 

1. user loads a page;
2. the javascript invokes the frontend service providing the cookie, page URL and date via REST call;
3. the frontend checks the cookie, generating one if it's not present in the HTTP headers; 
4. the frontend invokes the API Gateway to track the page via REST;
5. the API Gateway publishes a new message into the queue with the page information;
6. the messaging queue delivers the message to the PageAccess service; 
7. the PageAccess service stores the page information into the database. 

## New Contact 

1. user loads the contact page, provides the email, and submits the form;
2. the javascript invokes the frontend service providing the cookie and email;
3. the frontend checks the cookie, generating one if it's not present in the HTTP headers; 
4. the frontend invokes the API Gateway to store the contact information via REST;
5. the API Gateway publishes a new message into the queue with the contact information;
6. the messaging queue delivers the message to the contact service; 
7. the contact service stores the new contact information into the database. 

## Contact report 

1. user loads the reporting page; 
2. the frontend invokes the API Gateway to retrieve all contacts via REST;
3. the API Gateway invokes the contact service to get all contacts via REST; 
4. the frontend returns a list of links, one per contact, to construct the reporting page;

## Pages Accessed report 

1. user clicks one of the links returned by the contact report; 
2. the link defines the address of the page access report, specifying the cookie associated with the contact; 
3. the frontend is invoked and delagates to the API Gateway the task of retrieving the pages accessed by the contact; 
4. the API Gateway invokes the PageAccess service to get all pages associated to the user identifier; 
5. the frontend returns a list of pages to construct the report.

# Implementation

- Spring boot is used to implement the services;
- RabbitMQ is the messaging queue technology; 
- H2 is an in-memory database used for the POC, although the target is to have a persistent database to allow service load balacing;
- Docker is the platform to execute the system using containers.

# Additional notes 

Some aspects are critical for real products, but not implemented in this prototype, yet.

- the services must provide information using paging techniques to avoid huge amounts of data being transfered and stored in intermediate componentes; 
- security: authorization, authentication, accounting; 
- distributed monitoring and tracing; 
- distributed logging collection and aggregation. 
