# Categories
CPG Categories

## Routes

## **GET** - `/v2/categories`
**Returns**:
```json
[
  {
    "name": "string",
    "description": "string",
    "private": "boolean",
    "images(?)": ["id"],
  }
]
```

## **GET** - `/v2/categories/:id`
### `:id` : The id of category.
**Returns**:
```json
{
  "name": "string",
  "description": "string",
  "private": "boolean",
  "images(?)": ["id"],
}
```

## **GET** - `/v2/categories/:id/products`
### `:id` : The id of category.
**Returns**:
```json
[
    "id": "number",
    "uid": "string",
    "name": "string",
    "description": "string",
    "category_uid": "string",
    "stock": "number",
    "BStock": "Boolean",
    "hidden": "Boolean",
    "special": "boolean",
    "payment_type": "string",
    "price": "number",
    "setup_fee": "number",
    "images(?)": ["object"],
    "tax_rate": "number",
    "recurring_method(?)": "",
    "module_name": "string",
    "modules": [
      {
       "name": "string",
       "value": "string"
      } 
    ]
]
```

## **POST** - `/v2/categories`
**Input**:
```json
{
  "name": "string",
  "description": "string",
  "private": "boolean",
  "images(?)": ["id"],
}
```

**Returns**:
```json
"uid": "string"
```

## **PATCH** - `/v2/categories/:id`
### `:id` : The id of category.
**Input**:
```json
{
  "name": "string",
  "description": "string",
  "private": "boolean",
  "images(?)": ["id"],
}
```

## **PUT** - `/v2/categories/:id`
### `:id` : The id of category.
**Input**:
```json
{
  "name": "string",
  "description": "string",
  "private": "boolean",
  "images(?)": ["id"],
}
```

## **DELETE** - `/v2/categories/:id`
### `:id` : The id of category.