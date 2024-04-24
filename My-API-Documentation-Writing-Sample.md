This is the technical writing portfolio of Prem Kumar.

# Sample Stripe API Documentation
## Introduction
What is Stripe. What is this API all about. Use this API for financial services.

## How to connect to the Stripe API 
   To connect to the Stripe API, you need to use the [BASE URL](https://api.stripe.com/) base URL 

You also need to register for an account on stripe.com to be able to get full access.

## How to authenticate to the Stripe API
Go to Stripe, click the Reveal Test Key, and obtain the Secret Code.
Stripe API supports the following types of authentication.
Authentication - Bearer Token: pk_test_51P94yuSIrXqJVl9PK1iBos8oszju7ddKkFz0vURvJl8IvkzaMSZiBBd7VmeocDMnRrcckr9npfMlPMF9fFj1NzW4008p6kb1JS

## Requests and Responses of the Stripe API
What are the requests you can use?


What are the responses you can expect?

## Functionality
As a developer, using the Stripe API. You can...
Check Balance
Create Charges
Work with Customers

### Balance
`GET`
You can perform only GET operation with this request.
Endpoint for this operation:

`{{baseUrl}}/v1/balance`

### Responses
Responses will return standard codes as follows:

`401` Unauthorized

### Parameters
When to use it
Is it a string, integer, JSON file, optional/mandatory, enter an example.
