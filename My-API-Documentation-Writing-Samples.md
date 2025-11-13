This is part of the technical writing portfolio of Shannon Mitchell.

# Sample Stripe API Documentation
## Introduction
 -> what is Stripe; what's this API all about; Use this API for financial management of online stores.
## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on Stripe.com to be able to get full access.

## How to Authenticate to the Stripe API
go there do that obatin the API key.
Stripe API supports the following types of authentication:
- bearer token, etc.
The Stripe API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).

Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.

Your API keys carry many privileges, so be sure to keep them secure! Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and Responses of the Stripe API

What ar eteh requests you can use.
What can you expect as a response.

## Functionality
Explain what you can do with this particular API.

As a developer using the stripe API you can (balances, charges, customers, etc.):
- Check the balance on a credit card
- ...

### Balance
You can use the balance request to find out what the amount available is on the credit card.

`GET` operation is possible only for this request.
End-point for this operation: 
`{{baseUrl}}/v1/balance`


### Responses
Responses will return standard codes.

Response Code 200 OK
Response Code 400 Bad Request

#### Parameters:

parameter1 - 





