# VE API endpoints

These API endpoints allow registered API users to access data from the Vie d'Elegance web application. The products offered are: 
1. users API
2. products API 
3. transactions API

To access this data an API key and in some cases an API token must be provided. API keys are permanent unless updated or revoked by the API user or the admin. API tokens expire within an hour of their creation after which a new token must be generated.

API users can access their portal, where they can register for these products and generate new keys and tokens, using their username and API key. The URL to access the portal is as shown below: 

/api/_[username]_?key=_[API key]_