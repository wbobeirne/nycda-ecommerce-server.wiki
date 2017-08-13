### Table of Contents

* [Responses](#responses)
  * [Success Responses](#success-responses)
  * [Error Responses](#error-responses)
* [Endpoints](#endpoints)
  * [Products](#products)
    * [GET `/products`](#get-products)
    * [GET `/products/:productId`](#get-products-productid)
  * Orders
    * [POST `/order`](#post-order)
    * [GET `/order/:orderId`](#get-order-orderid)

## Response Types

Responses from the API only come in two flavors, successful ones, and errorous ones. The response is always a JSON object that has the same shape, depending which of the two it is.

### Success Responses

Any 2XX response means everything went OK. It'll always have this shape, a lone `data` key:

```js
{
  data: {
    /* ... */
  },
}
```

Data could have any number of keys in it, but it'll always be an object.

### Error Responses

Any 4XX or 5XX response means something went wrong. It'll always have this shape, a lone `error` key:

```js
{
  error: {
    code: 500, // The code of the response, 4XX or 5XX
    type: "SOME_ERROR", // A developer-readable error "type"
    message: "Something went wrong!", // A user-readable error message
    data: { /* ... */ }, // OPTIONAL: Some data about what went wrong
  }
}
```