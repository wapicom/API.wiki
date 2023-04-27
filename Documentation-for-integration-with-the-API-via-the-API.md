Warehouse API is a service that provides easy and understandable working with warehouses and courier services throughout the Europe.

How the process works:

*   you send an order via API to the WAPI system
*   the order gets into the WAPI system (if there are no errors, lack of leftovers, etc.)
*   the WAPI system sends the order to the warehouse system
*   the warehouse picks and packs the parcel and passes the parcel to the courier
*   the parcel goes to the final customer

Each of these stages is marked with a certain status (Pending >> Assigned to Partner >> Dispatched >> In Transit >> Delivered / Returning>Returned), which you can both get from the API and see in the interface of the WAPI system.

In this document you will find the technical information regarding API work and methods. If you have any questions, feel free to ask your manager or WAPI IT support. Also you can use our [FAQ](https://support.wapi.com/) (available after getting an access to the system).

## API access

API base URLs are:

Test environment: https://warehouse-api-test.azurewebsites.net/api

Production environment: https://warehouse-api.azurewebsites.net/api

The endpoint is protected by the authentication token. The personalizes token is provided to each client via x-client-id HTTP header. Production and test environments has different tokens and hash keys. Also a login and password for the test and production environment required. They are different for test and production environments. Please ask WAPI It team for credentials.

Virtual products for test requests must be "Demo Product-1" and "Demo Product-2". Also it is important to indicate in the request the country of delivery "ES" or "IT".

Link to the production user interface: https://my.wapi.com/ (please ask your manager for an access).

Message signing
For the message signing the HMAC-SHA1 is used

Hash key (e.g. HMAC secret) will be provided personally
A signature should be indicated in the x-signature HTTP header