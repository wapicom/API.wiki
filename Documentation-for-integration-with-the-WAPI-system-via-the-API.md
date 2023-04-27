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

API base URL is:

https://first.wapi.com:4443/API/hs/v1/ExternalAPI/APIIntegration/{method}

The endpoint is protected by the authentication token. The personalizes token is provided to each client via token HTTP header. Please ask WAPI It team for a token.


Link to the production user interface: https://my.wapi.com/ (please ask your manager for an access).

Message signing
For the message signing the HMAC-SHA1 is used

Hash key (e.g. HMAC secret) will be provided personally
A signature should be indicated in the x-signature HTTP header

## How to send order to WAPI
>`POST /CreateOrder`

```
{
"order":
{
  "id":"2c6991de-87e8-42e9-bfc9-992be1cc7e95", // <font size = 5> Пожалуйста, введите текст здесь </font> Uuid of the order in your system. Required
  "number":"712838612", // String, number of the order in your system. Not required
  "externalNumber":"982782587RR" // String, number, external order number from a marketplace or something like that. Not required  
} ,

"date":"2023-04-25T10:54:12", // Date of the order in UTC. Required
"taxIncludedInPrice":true, // Boolean, used for the invoices for the orders to the customs zone. True by default. If you specify it as "false" - you need to fill "tax" field in the product line section. Not required
"comment":"some comment ", // String, this comment is not for warehouse or carrier service (comment for warehouse or carrier service see below). Not required
"currency":"EUR", // String, used for the invoices for the orders to the customs zone. Code of currency by ISO-(4217). Required for customs zone orders
"preferredDeliveryDate":"2023-04-27T10:54:12", // The day when the order should be delivered to the buyer. The mechanism calculates approximately when to send the order to the warehouse based on the delivery time statistics. Not required

"products":
[
  {
    "product":
        {
        "name":"Best product", // String, name of the product. Required
        "sku":"AA19-55", // String - SKU or alias of the product. Required
        "id":"2c6991de-87e8-42e9-bfc9-992be1cc7e95", // String, product's uuid in your system. Required
        "barcode":"123766912311" // String (250), barcode of product. Not required 
        },
    "quantity": 2, // Number, how many items of of this product line. Required
    "price":10.00, // Number, the price of this product line. Required
    "discount": 2.00, // Number, amount of discount of this product line. Not required
    "tax":3.00, // Number, amount of tax for this product line. If tax is not included in "cod" field, you need to specify "taxIncludedInPrice" field as False. Not required
    "total": 18.00, // Number, total amount = (price - discount plus tax) of this product line. Required for customs zone orders. If this is a COD-order, "total" is equal to "cod" field. Required for customs zone orders
    "cod": 18.00, // Number, amount of cash-on-delivery. Required for cash-on-delivery orders
    "lineId": "1", // String, Number  - id for synchronization with your system when a few same goods in one order. You can use just line number for example
    "additionalService":false // Boolean, is it an additional service (for example - additional packing matherial)
    },
    {
    "product":
          {
        "name":"Delivery", // String, Product name  
        "sku":"", //String - sku or alias of product
        "id":"2c6991de-87e8-42e9-bfc9-992be1cc7e95", ////String,Number   uuid in your system
        "barcode":"" //String (250), barcode of product       
        },
    "quantity": 1, //Number
    "price":5.00, //Number , can be 0.00 (example for free delivery)
    "discount": 0.00, // Number - amount of discount by product line
    "total": 5.00, // Number, total amount without discount and by product line
    "cod":5.00, // Number, amount of cash-On-Delivery
    "lineId":"2", //Srting, Integer  - id for syncronization with your system when a few same goods in one order. You can use just line number for example
    "tax":0.50, // Number, amount of tax for line
    "additionalService":true //Boolean, is it an additional service (for example - additional packing matherial)
    }
],

 

"warehouse":
        {"code":"ITWH6", //code of Warehouse if you wish choose this warehouse for send parcel
        "name":"TWE - IT", // String, name of warehouse
        "mandatory":true, //Boolean, if you select false - this warehouse will be concider as priority
        "comment":"Some comment for warehouse" //String - text that will be received to warehouse like additional info 
    },
"courierService":
        {"name":"CorreosExpress", // String, name of courier Service
        "mandatory":true, //Boolean, if you select false - this courier service will be concider as priority
        "comment":"Some comment for carrier" //String - text that will be received to warehouse like additional info 
        },        
"receiver": 
    {  
        "fullName":"receiver name", //String, content full name, last name or other
        "phone":"123456789", //String 
        "email":"test@test.com",//String, only with one email address
        "address":"Via San Dionigi, 19", // String, content street, building, apartment, etc.
        "city":"Venice", //String
        "country":"IT",    //String, Code of Country in Alpha-2 code
        "zipCode":"30123" //String
    },
"pickUpPoint":
    {
    "id": "NTM07M" ,
    "description": "supermercato di la pescado" ,
    "name": "point NTM07M" ,
    "address": "Calle di la vino blanco, 2"  ,
    "city": "Venice" ,
    "country":"IT",
    "zipCode":"30123"
    },
"selfCollect":true, // Boolean - 
"ReasonForExport":"sale", //String (50) "sale" for default - free text with reason for custom service


 

"attachments":[
    {
    "name" : "name of a file", //String, name of file with extention
    "body" : "base64 string of byte array (binary object of file)", 
    "type" : "Invoice" //String
    }
    ]

}
```
