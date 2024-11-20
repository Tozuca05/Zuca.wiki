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

<html>
<body>
<!--StartFragment--><h3>2. Get Product Details</h3><h4>Description</h4><p>Fetch detailed information about a specific clothing product using its unique ID.</p><h4>Endpoint</h4><p><code>GET /api/products/{id}</code></p><h4>Query Parameters</h4>
Parameter | Type | Description | Required
-- | -- | -- | --
id | Int | ID of the product to retrieve details for. | Yes

<h4>Example Requests</h4><ul><li>Default pagination:<pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">plaintext</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-plaintext">GET http://example.com/api/products/paginate
</code></div></div></pre></li><li>Custom pagination:<pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">plaintext</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-plaintext">GET http://example.com/api/products/paginate?per_page=5&amp;page=2
</code></div></div></pre></li></ul><h4>Example Response</h4><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
    <span class="hljs-attr">"data"</span><span class="hljs-punctuation">:</span> <span class="hljs-punctuation">[</span>
        <span class="hljs-punctuation">{</span>
            <span class="hljs-attr">"id"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">3</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"name"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Black Leather Jacket"</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"price"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">120000</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"url"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"http://example.com/products/3"</span>
        <span class="hljs-punctuation">}</span><span class="hljs-punctuation">,</span>
        <span class="hljs-punctuation">{</span>
            <span class="hljs-attr">"id"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">4</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"name"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"White Linen Shirt"</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"price"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">40000</span><span class="hljs-punctuation">,</span>
            <span class="hljs-attr">"url"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"http://example.com/products/4"</span>
        <span class="hljs-punctuation">}</span>
    <span class="hljs-punctuation">]</span><span class="hljs-punctuation">,</span>
    <span class="hljs-attr">"meta"</span><span class="hljs-punctuation">:</span> <span class="hljs-punctuation">{</span>
        <span class="hljs-attr">"current_page"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">2</span><span class="hljs-punctuation">,</span>
        <span class="hljs-attr">"last_page"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">10</span><span class="hljs-punctuation">,</span>
        <span class="hljs-attr">"per_page"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">5</span><span class="hljs-punctuation">,</span>
        <span class="hljs-attr">"total"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">50</span>
    <span class="hljs-punctuation">}</span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre><hr><h2>Meta Fields</h2><ul><li><code>current_page</code>: Current page number being displayed.</li><li><code>last_page</code>: Total number of pages available.</li><li><code>per_page</code>: Number of products per page.</li><li><code>total</code>: Total number of products in stock.</li></ul><hr><h2>How to Use the API</h2><h3>1. Setup an HTTP Client</h3><p>You can interact with the API using:</p><ul><li><a rel="noopener" target="_new" href="https://www.postman.com/"><span>Postman</span></a> for testing requests.</li><li>cURL for command-line usage.</li><li>Integration into your code using any programming language.</li></ul><h3>2. Example Request with cURL</h3><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">curl -X GET http://example.com/api/products
</code></div></div></pre><h3>3. Handle API Responses</h3><ul><li><strong>Successful Response:</strong> Status <code>200</code> with JSON data.</li><li><strong>Error Handling:</strong> Verify the endpoint URL and query parameters.</li></ul><h3>4. Example PHP Integration</h3><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">php</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-php"><span class="hljs-meta">&lt;?php</span>

<span class="hljs-variable">$url</span> = <span class="hljs-string">"http://example.com/api/products"</span>;
<span class="hljs-variable">$ch</span> = <span class="hljs-title function_ invoke__">curl_init</span>();
<span class="hljs-title function_ invoke__">curl_setopt</span>(<span class="hljs-variable">$ch</span>, CURLOPT_URL, <span class="hljs-variable">$url</span>);
<span class="hljs-title function_ invoke__">curl_setopt</span>(<span class="hljs-variable">$ch</span>, CURLOPT_RETURNTRANSFER, <span class="hljs-literal">true</span>);
<span class="hljs-variable">$response</span> = <span class="hljs-title function_ invoke__">curl_exec</span>(<span class="hljs-variable">$ch</span>);
<span class="hljs-title function_ invoke__">curl_close</span>(<span class="hljs-variable">$ch</span>);
<span class="hljs-variable">$data</span> = <span class="hljs-title function_ invoke__">json_decode</span>(<span class="hljs-variable">$response</span>, <span class="hljs-literal">true</span>);

<span class="hljs-keyword">if</span> (<span class="hljs-variable">$data</span>) {
    <span class="hljs-keyword">foreach</span> (<span class="hljs-variable">$data</span> <span class="hljs-keyword">as</span> <span class="hljs-variable">$product</span>) {
        <span class="hljs-keyword">echo</span> <span class="hljs-string">"Name: <span class="hljs-subst">{$product['name']}</span>\n"</span>;
        <span class="hljs-keyword">echo</span> <span class="hljs-string">"Price: <span class="hljs-subst">{$product['price']}</span>\n"</span>;
        <span class="hljs-keyword">echo</span> <span class="hljs-string">"Description: <span class="hljs-subst">{$product['description']}</span>\n"</span>;
    }
} <span class="hljs-keyword">else</span> {
    <span class="hljs-keyword">echo</span> <span class="hljs-string">"Error fetching data."</span>;
}
<span class="hljs-meta">?&gt;</span></code></div></div></pre><!--EndFragment-->
</body>
</html>2. Get Product Details
Description
Fetch detailed information about a specific clothing product using its unique ID.

Endpoint
GET /api/products/{id}

Query Parameters
Parameter	Type	Description	Required
id	Int	ID of the product to retrieve details for.	Yes
Example Request
plaintext
Copiar código
GET http://example.com/api/products/1
Example Response
json
Copiar código
{
    "id": 1,
    "name": "Blue Denim Jacket",
    "description": "Classic denim jacket with button closure",
    "price": 45000,
    "stock_quantity": 15,
    "url": "http://example.com/products/1"
}
3. Product Pagination
Description
Allows paginated retrieval of clothing products, enabling the client to manage large datasets efficiently.

Endpoint
GET /api/products/paginate

Query Parameters
Parameter	Type	Description	Required
per_page	Int	Number of products to display per page.	No
page	Int	Page number to retrieve.	No
Example Requests
Default pagination:
plaintext
Copiar código
GET http://example.com/api/products/paginate
Custom pagination:
plaintext
Copiar código
GET http://example.com/api/products/paginate?per_page=5&page=2
Example Response
json
Copiar código
{
    "data": [
        {
            "id": 3,
            "name": "Black Leather Jacket",
            "price": 120000,
            "url": "http://example.com/products/3"
        },
        {
            "id": 4,
            "name": "White Linen Shirt",
            "price": 40000,
            "url": "http://example.com/products/4"
        }
    ],
    "meta": {
        "current_page": 2,
        "last_page": 10,
        "per_page": 5,
        "total": 50
    }
}
Meta Fields
current_page: Current page number being displayed.
last_page: Total number of pages available.
per_page: Number of products per page.
total: Total number of products in stock.
How to Use the API
1. Setup an HTTP Client
You can interact with the API using:

[Postman](https://www.postman.com/) for testing requests.
cURL for command-line usage.
Integration into your code using any programming language.
2. Example Request with cURL
bash
Copiar código
curl -X GET http://example.com/api/products
3. Handle API Responses
Successful Response: Status 200 with JSON data.
Error Handling: Verify the endpoint URL and query parameters.
4. Example PHP Integration
php
Copiar código
<?php

$url = "http://example.com/api/products";
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);
$data = json_decode($response, true);

if ($data) {
    foreach ($data as $product) {
        echo "Name: {$product['name']}\n";
        echo "Price: {$product['price']}\n";
        echo "Description: {$product['description']}\n";
    }
} else {
    echo "Error fetching data.";
}
?>