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