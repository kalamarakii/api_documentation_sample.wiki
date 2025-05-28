This is the technical writing portfolio of Maria Michailidi

#Sample Stripe API Documentation
##Introduction
What is Stripe? Use this API for an online payment processing and credit card processing platform for businesses.
## How to connect to the Stripe API.
To connect to the Stripe API, you need to use the following url:https://api.stripe.com
You also need to register for an account on stripe.com, to be able to get full access. 

## How to Authenticate to the Stripe API
go there....do that...obtain the API key.
Stripe API support the following types of authentication:
-bearer token...
give an example how it may look like: "Authorization: Bearer sk_test_51RTIpz4eDhhWf4Lff2Vmz4LsAmQKisVRkw8ld3oKQOEZ0HwGj5kYDhTgNz8uGrk2DDs99NZl1Pss2jlcAZo1mgWN00ljRmOUX6" 

## Requests and Response of the Stripe API


What are the requests you can use...
What can you expect as a response...


## Functionality
What can one do using the Stripe API?

As a developer using the Stripe API you can:
-Create the balance on a credit card 

### Balance
You can use the balance to find out whatis the amount on a credit card

`GET` operation is possible only for this request
End-point for this operation:
`{{baseUrl}}/v1/balance`

### Responses
Responses will return standard codes.
Response Code 200: OK
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "czk",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "czk",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "czk"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "czk"`
            `}`
        `]`
    `}`
`}`
### Parameters:
`Parameter 1` - This is when you should use it. Optional/Mandatory. Do we have prefixed values.
