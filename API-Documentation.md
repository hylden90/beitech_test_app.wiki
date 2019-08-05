## REST API Documentation
Currently there is only one endpoint in the api _/orders/_ and it handles two http methods:

### GET Method
Gets orders based on customer and a time range.

Url query string example: `/orders?customer=1&from=2019-07-30&to=2019-08-03`

### POST Method
Posts a new order candidate to the system, accepts JSON format as body to represent order candidate, i.e:
```json
{
    "customer":1,
    "products":[1,2]
}
```