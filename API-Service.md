# API Documentation

## Overview
This API provides access to clothing store data, enabling integration with external applications. The API supports fetching details about products in stock, including product names, prices, descriptions, and stock quantities. Responses are in JSON format for easy consumption.

---

## Base URL
`http://example.com/api/products`

---

## Endpoints

### 1. Get All Products in Stock
#### Description
Retrieve a list of clothing products available in stock. Only items with a stock quantity greater than zero will be returned.

#### Endpoint
`GET /api/products`

#### Example Request
```plaintext
GET http://example.com/api/products

[
    {
        "id": 1,
        "name": "Blue Denim Jacket",
        "description": "Classic denim jacket with button closure",
        "price": 45000,
        "stock_quantity": 15,
        "url": "http://example.com/products/1"
    },
    {
        "id": 2,
        "name": "Red Cotton T-Shirt",
        "description": "Comfortable cotton t-shirt",
        "price": 20000,
        "stock_quantity": 30,
        "url": "http://example.com/products/2"
    }
]
```

# Product Details

## Description
Fetch detailed information about a specific clothing product using its unique ID.



***


## Endpoint
GET /api/products/{id}

## Query Parameters
| Parameter | Type | Description                                                     | Required |
|-----------|------|-----------------------------------------------------------------|----------|
| `id`      | Int  | Defines the ID number of the product for which we want details. | Yes      |

---

## Request Example
```plaintext
GET http://34.71.100.126/public/api/products/1