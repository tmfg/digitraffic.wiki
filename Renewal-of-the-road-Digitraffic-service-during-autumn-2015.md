# Renewal of the road Digitraffic service

The road traffic part of Digitraffic will be renewed by the end of August. The purpose of the renewal is to close down the old Pro Digitraffic service and bring the whole API under the digitraffic.fi domain name.

The API development will continue during autumn with new API types and content. All data will be shared according to the principles of open data under the Creative COmmons 4.0 BY license.

### API differences

The important changes of the new API, when compared to the old Pro- and Open Digitraffic services,  are:

* new address space. The API will be available in http://road.digitraffic.fi (CNAME for tie.digitraffic.fi)
* authentication is no longer needed: After the renewal the API will work without any http basic auth, ws-authentication or http header parameters.

### Road weather cameras

The delivery URL for the road weather camera images will be changed. The new address is not confirmed yet, but it'll be available in the RWS preset messages in the baseUrl parameter just like before.

### Traffic disorders

The traffic disorders API will change: An API call without the maxAge element will return all announcements those were made during the last 100 minutes. If the maxAge element is used the API will work just like before.
