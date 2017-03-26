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
We use operation name 'syncCatalogData"
