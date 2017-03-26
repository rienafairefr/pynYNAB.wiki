## Reverse-engineering process
I've setup a Fiddler proxy between my browser and the internet, with https decrypting. I could then see the calls that are done to the app.youneedabudget.com website, the api endpoints and protocol. I've reverse-engineered a protocol that seems to correctly read and write to nYnab data, I'll try to explain here the final result.

## The endpoint and communication

The 'https://app.youneedabudget.com/api/v1/catalog' endpoint is used for authentication, and back and forth communication with the API once authenticated.
It expects data as a json-encoded dictionary and returns a json-encoded dictionary. The returned data can contain an 'error' field that would indicate a potential error, type of error etc. look at nYnabConnection::dorequest method for some details

## Authentication
It is a simple user/password authentication scheme, pynYnab needs to use user and password in cleartext in order to login to nYnab on behalf of an user.
Login request is a POST to the endpoint, with the header X-YNAB-Device-Id set, which is a randomly generated UUID, and we add login request data as a json-encoded dictionary 

    {"email": email, "password": password, "remember_me": True, "device_info": {"id": device_id}

We get back a session_token, we then use it in all requests to read or modify data by adding it as 'X-Session-Token' header. We also get the user in the 'user', we store its id for future use

## The objects

Many, if not all, objects in the nYnab realm are identified by an id which is a UUID.
The web-app is organised around a root nYnab object that stores entities, grouped in two categories, budget entities and catalog entities.
budget entities are things like transactions, categories, monthly budgets, etc
catalog entities are things like user, which budget is opened by which user, user settings

## The protocol
All the back-and-forth between client and server is done through the changed_entities field. 
Let's say we want to retrieve data from the server for the catalog object.
The request dictionary is:

    {'opname':opname,
     'starting_device_knowledge':starting_device_knowledge,
     'ending_device_knowledge':ending_device_knowledge,
     'device_knowledge_of_server':device_knowledge_of_server,
     'changed_entities':changed_entities}

with opname = syncCatalogData, and the other fields depend on client/server knowledge

### Knowledge
Knowledge is basically a way for the web app to permit asynchonous modifications of the server data. When the server data can be modified by different clients with different levels of knowledge about the server data. It ensures there can be no data corruption on the server. There are two knowledges, the client and the server knowledge. When we receive data from the server, the server will tell at which knowledge this data corresponds. Then when the client sends back modified data, if the device_knowledge_of_server doesnt match with what the server has on record about what the client knows, it will fail. Server knowledge doesn't seem to be an increasing value like a number of seconds since a certain time, it's more like a random value, could be a hash value for the overall user data, seemingly akin to the SHA-1 hash that is used by git to uniquely identify a commit. 

When the catalog or budget objects are not yet synced, just created, the client knowledge is 0. So we send starting_device_knowledge=0, ending_device_knowledge=0, device_knowledge_of_server=0 and changed_entities={}

We then receive back a sync_data dictionary, containing the change in the state of the server.
