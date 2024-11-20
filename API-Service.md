# API Documentation

## Overview
This API provides access to clothing store data, enabling integration with external applications. The API supports fetching details about products in stock, including product names, prices, descriptions, and stock quantities. Responses are in JSON format for easy consumption.

---

## Base URL
`http://34.95.217.80/public/api/products`

---

## Endpoints

### 1. Get All Products in Stock
#### Description
Retrieve a list of clothing products available in stock. Only items with a stock quantity greater than zero will be returned.

#### Endpoint
`GET /api/products`

#### Example Request
```plaintext
GET http://34.95.217.80/public/api/products

[
    {
        "id": 1,
        "name": "Blue Denim Jacket",
        "description": "Classic denim jacket with button closure",
        "price": 45000,
        "stock_quantity": 15,
        "url": "http://34.95.217.80/public/api/products/1"
    },
    {
        "id": 2,
        "name": "Red Cotton T-Shirt",
        "description": "Comfortable cotton t-shirt",
        "price": 20000,
        "stock_quantity": 30,
        "url": "http://34.95.217.80/public/api/products/2"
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
GET http://34.95.217.80/public/api/products/1
```
# How to Use the API
## 1. Setup an HTTP Client
You can interact with the API using:

[Postman](https://www.postman.com/) for testing requests.
cURL for command-line usage.
Integration into your code using any programming language.
## 2. Example Request with cURL
bash
Copiar código
curl -X GET http://example.com/api/products
## 3. Handle API Responses
Successful Response: Status 200 with JSON data.
Error Handling: Verify the endpoint URL and query parameters.
## 4. Example PHP Integration
php
Copiar código
```php
<?php
use Illuminate\Support\Facades\Http;
    // URL of the external API
    $apiUrl = 'http://34.95.217.80/public/api/products';

    // Make the API request
    $response = Http::get($apiUrl);

    // Check if the request was successful
    if ($response->successful()) {
        $partnerProducts = $response->json();
    } else {
        // Handle the error if the request fails
        $partnerProducts = [];
        // You can add error messages or logs here
    }

    $viewData = [];
    $viewData['partnerProducts'] = $partnerProducts;  
```
Then you can used it like this (example using Laravel)
```php
    @foreach ($viewData["partnerProducts"] as $product)
        <div class="col-md-4 col-lg-3 mb-2">
            <div class="card product-card">
                <div class="card-footer text-center">
                    <strong>{{ $product['name'] }}</strong>
                </div>
                <div class="card-footer text-center">
                    <strong>{{ $product['stock'] }}</strong>
                </div>
                <div class="card-body text-center">
                    <a href="{{ $product['link'] }}" class="btn btn-primary" target="_blank">View Product</a>
                </div>
                <div class="card-footer text-center">
                    <strong>Price: ${{ number_format($product['price'], 2) }}</strong>
                </div>
            </div>
        </div>
    @endforeach
```
