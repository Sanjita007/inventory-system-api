# Inventory System API 1.0 Documentation

## Overview & Configuration

- **Postman Collection:** `inventory-system API 1.0` (schema v2.1.0)  
- **Base URL:** `https://localhost:7109` (`{{baseUrl}}`)  
- **Authentication:** Bearer Token (`Authorization: Bearer {{Token}}`) configured at the collection level.  
  - Calling `POST /api/v1/user/login` runs a test script that extracts `data.token` from the JSON response and stores it in both `pm.environment` (`Token`) and collection variables (`Token`).  
- **Default Content Type:** `application/json` for JSON `POST` and `PUT` payloads.  
- **Responses:** All endpoints in the collection define a `200 OK` example response (with empty body templates in the exported collection).

---

## Endpoint Summary (All 46 Endpoints)

1. **Unit & Compound Units** (12 endpoints)  
2. **Dashboard** (3 endpoints)  
3. **Product** (9 endpoints)  
4. **ProductGroup** (6 endpoints)  
5. **PurchaseInvoice** (6 endpoints)  
6. **Report** (2 endpoints)  
7. **SalesInvoice** (6 endpoints)  
8. **Tax** (5 endpoints)  
9. **User** (7 endpoints)  
10. **Utility** (1 endpoint)

---

## 1\. Unit & Compound Units (`/api/v1/Unit`)

### 1.1 `GET /api/v1/Unit`

Retrieve all units.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 1.2 `POST /api/v1/Unit`

Create a new unit.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": "<integer>",
  "name": "<string>",
  "remarks": "<string>",
  "symbol": "<string>"
}
```

- **Response:** `200 OK`

### 1.3 `PUT /api/v1/Unit`

Update an existing unit.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": "<integer>",
  "name": "<string>",
  "remarks": "<string>",
  "symbol": "<string>"
}
```

- **Response:** `200 OK`

### 1.4 `GET /api/v1/Unit/:id`

Retrieve a single unit by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `5092`)  
- **Response:** `200 OK`

### 1.5 `DELETE /api/v1/Unit/:id`

Delete a unit by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `5092`)  
- **Response:** `200 OK`

### 1.6 `GET /api/v1/Unit/Convert`

Convert a numeric value from a current unit to a default unit.

- **Auth:** Bearer (`{{Token}}`)  
- **Query Parameters:**  
  - `defaultUnitID` (integer, e.g., `22`)  
  - `currentUnitID` (integer, e.g., `23`)  
  - `valueToConvert` (double, e.g., `10`)  
- **Response:** `200 OK`

### 1.7 `GET /api/v1/Unit/Related`

Retrieve units related to a base unit.

- **Auth:** Bearer (`{{Token}}`)  
- **Query Parameters:**  
  - `baseUnitID` (integer, e.g., `22`)  
- **Response:** `200 OK`

### 1.8 `GET /api/v1/Unit/Compound`

Retrieve all compound unit relationships.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 1.9 `POST /api/v1/Unit/Compound`

Create a compound unit relationship.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "unitID": 5091,
  "parentUnitID": 5090,
  "remarks": "some remarks",
  "relationValue": 14.26
}
```

- **Response:** `200 OK`

### 1.10 `PUT /api/v1/Unit/Compound`

Update a compound unit relationship.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": 8,
  "unitID": 28,
  "parentUnitID": 27,
  "remarks": "",
  "relationValue": 12.00000
}
```

- **Response:** `200 OK`

### 1.11 `GET /api/v1/Unit/Compound/:id`

Retrieve a compound unit relationship by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `9`)  
- **Response:** `200 OK`

### 1.12 `DELETE /api/v1/Unit/Compound/:id`

Delete a compound unit relationship by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `9`)  
- **Response:** `200 OK`

---

## 2\. Dashboard (`/api/v1/Dashboard`)

### 2.1 `GET /api/v1/Dashboard/SalesPurch`

Retrieve sales and purchase dashboard metrics.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 2.2 `GET /api/v1/Dashboard/Products`

Retrieve product dashboard metrics.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 2.3 `GET /api/v1/Dashboard/Recent`

Retrieve recent activity/transactions for the dashboard.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

---

## 3\. Product (`/api/v1/Product`)

### 3.1 `GET /api/v1/Product`

Retrieve all products.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 3.2 `POST /api/v1/Product`

Create a new product.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "engName": "Test Product a",
  "nepName": "परीक्षण 1",
  "groupID": 72,
  "code": "TP00133",
  "depotID": 0,
  "remarks": "integration test",
  "unitID": 18,
  "unitName": "litre",
  "unitSymbol": "ltr",
  "salesRate": 100.0000,
  "openingQuantity": 0.00000,
  "purchaseRate": 90.00000,
  "purchaseDiscount": 0,
  "totalValue": 0,
  "image": null,
  "imageBase64": null,
  "isBuiltIn": false,
  "isActive": true,
  "createdBy": "root",
  "createdDate": null,
  "modifiedBy": null,
  "modifiedDate": null,
  "backColor": "0",
  "isVatApplicable": true,
  "isInventoryApplicable": true,
  "debtorsID": null,
  "rentDate": null,
  "quantity": 0,
  "isDecimalApplicable": false,
  "contactPerson": null,
  "address1": null,
  "address2": null,
  "city": null,
  "telephone": null,
  "email": null,
  "company": null,
  "website": null,
  "companyID": 1,
  "parentProductID": null,
  "size": null,
  "taxID": 1,
  "conversionRate": 1
}
```

- **Response:** `200 OK`

### 3.3 `PUT /api/v1/Product`

Update an existing product.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:** Same schema as `POST /api/v1/Product`, including `"id": 17601`.  
- **Response:** `200 OK`

### 3.4 `GET /api/v1/Product/Details`

Retrieve detailed product records.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 3.5 `GET /api/v1/Product/Tree`

Retrieve products organized in a tree structure.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 3.6 `GET /api/v1/Product/Search`

Search products by code and/or name.

- **Auth:** Bearer (`{{Token}}`)  
- **Query Parameters:**  
  - `code` (string, e.g., `t`)  
  - `name` (string, e.g., `t`)  
- **Response:** `200 OK`

### 3.7 `GET /api/v1/Product/IsSquare/:num`

Check whether a number is a square.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `num` (required, integer, `<integer>`)  
- **Response:** `200 OK`

### 3.8 `GET /api/v1/Product/:id`

Retrieve a single product by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `16599`)  
- **Response:** `200 OK`

### 3.9 `DELETE /api/v1/Product/:id`

Delete a product by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `16599`)  
- **Response:** `200 OK`

---

## 4\. ProductGroup (`/api/v1/ProductGroup`)

### 4.1 `GET /api/v1/ProductGroup`

Retrieve all product groups.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 4.2 `POST /api/v1/ProductGroup`

Create a new product group.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "parentGroupID": 72,
  "parentGroupName": "Biscuits Product V",
  "engName": "Sugar Free Product",
  "nepName": "Sugar Free Product",
  "level": 1,
  "remarks": ""
}
```

- **Response:** `200 OK`

### 4.3 `PUT /api/v1/ProductGroup`

Update an existing product group.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": 9140,
  "parentGroupID": 72,
  "parentGroupName": "Biscuits Product V",
  "engName": "Sugar Free Products",
  "nepName": "Sugar Free Products",
  "level": 2,
  "remarks": ""
}
```

- **Response:** `200 OK`

### 4.4 `GET /api/v1/ProductGroup/Tree`

Retrieve product groups as a hierarchical tree.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 4.5 `GET /api/v1/ProductGroup/:id`

Retrieve a single product group by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `9140`)  
- **Response:** `200 OK`

### 4.6 `DELETE /api/v1/ProductGroup/:id`

Delete a product group by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, integer, `<integer>`)  
- **Response:** `200 OK`

---

## 5\. PurchaseInvoice (`/api/v1/PurchaseInvoice`)

### 5.1 `GET /api/v1/PurchaseInvoice`

Retrieve all purchase invoices.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 5.2 `POST /api/v1/PurchaseInvoice`

Create a purchase invoice.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "voucherNo": "00023",
  "entityName": "XYZ Services",
  "date": "2026-08-15T00:00:00",
  "totalQty": 9,
  "grossAmount": 875.0400,
  "specialDiscount": 0.0000,
  "netAmount": 875.0400,
  "totalAmount": 875.04000,
  "totalTCAmount": 0.00000,
  "tenderAmount": 968.00000,
  "changeAmount": 0.00000,
  "adjustmentAmount": 0.00000,
  "status": "UNPAID",
  "details": [
    {
      "id": 23624,
      "masterID": 18509,
      "productCode": "10001449",
      "productName": "MCV Digestive 250g",
      "productID": 8085,
      "quantity": 1,
      "price": 82.3000,
      "amount": 82.3000,
      "discPercent": 0.0000,
      "discount": 0.0000,
      "netAmount": 82.3000,
      "qtyUnitID": 29,
      "defaultUnitID": 29,
      "defaultUnitName": "Pieces",
      "defaultUnitSymbol": "pcs",
      "taxID": null,
      "taxAmount": 0.00000,
      "generalName": "",
      "remarks": null,
      "vatAmount": 0.00000,
      "totalAmount": 82.30000,
      "unitDetails": [
        {
          "id": 29,
          "defaultUnitID": 29,
          "name": "Pieces",
          "conversionRate": 1.00000
        }
      ]
    }
  ],
  "createdDate": null,
  "modifiedDate": null,
  "createdBy": null,
  "modifiedBy": null,
  "companyID": 1,
  "remarks": null
}
```

- **Response:** `200 OK`

### 5.3 `PUT /api/v1/PurchaseInvoice`

Update an existing purchase invoice.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:** Same invoice schema as `POST /api/v1/PurchaseInvoice`, including `"id": 8071`.  
- **Response:** `200 OK`

### 5.4 `GET /api/v1/PurchaseInvoice/Navigate`

Retrieve paginated purchase invoices.

- **Auth:** Bearer (`{{Token}}`)  
- **Query Parameters:**  
  - `pageNo` (integer, e.g., `1`)  
  - `rowPerPage` (integer, e.g., `10`)  
- **Response:** `200 OK`

### 5.5 `GET /api/v1/PurchaseInvoice/:id`

Retrieve a purchase invoice by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `8071`)  
- **Response:** `200 OK`

### 5.6 `DELETE /api/v1/PurchaseInvoice/:id`

Delete a purchase invoice by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `6065`)  
- **Response:** `200 OK`

---

## 6\. Report (`/api/v1/Report`)

### 6.1 `GET /api/v1/Report/GrossProfit`

Retrieve the gross profit report.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 6.2 `GET /api/v1/Report/Inventory`

Retrieve the inventory report.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

---

## 7\. SalesInvoice (`/api/v1/SalesInvoice`)

### 7.1 `GET /api/v1/SalesInvoice`

Retrieve all sales invoices.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 7.2 `POST /api/v1/SalesInvoice`

Create a sales invoice.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "voucherNo": "00144",
  "entityName": "SBC Securities",
  "date": "2019-09-15T00:00:00",
  "totalQty": 9,
  "grossAmount": 875.0400,
  "specialDiscount": 0.0000,
  "netAmount": 875.0400,
  "totalAmount": 875.04000,
  "totalTCAmount": 0.00000,
  "tenderAmount": 968.00000,
  "changeAmount": 0.00000,
  "adjustmentAmount": 0.00000,
  "status": "UNPAID",
  "details": [
    {
      "id": 223,
      "productCode": null,
      "productName": "MCV Digestive 250g",
      "productID": 8085,
      "quantity": 1,
      "price": 82.3000,
      "amount": 82.3000,
      "discPercent": 0.0000,
      "discount": 0.0000,
      "netAmount": 82.3000,
      "qtyUnitID": 29,
      "defaultUnitID": 29,
      "defaultUnitName": "Pieces",
      "defaultUnitSymbol": "pcs",
      "taxID": null,
      "taxAmount": 0.00000,
      "generalName": "",
      "remarks": null,
      "vatAmount": 0.00000,
      "totalAmount": 82.30000,
      "unitDetails": [
        {
          "id": 29,
          "defaultUnitID": 29,
          "name": "Pieces",
          "conversionRate": 1.00000
        }
      ]
    }
  ]
}
```

- **Response:** `200 OK`

### 7.3 `PUT /api/v1/SalesInvoice`

Update an existing sales invoice.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:** Same invoice schema as `POST /api/v1/SalesInvoice`, including `"id": 18509`, `"companyID": 1`, `"remarks": null`.  
- **Response:** `200 OK`

### 7.4 `GET /api/v1/SalesInvoice/Navigate`

Retrieve paginated sales invoices.

- **Auth:** Bearer (`{{Token}}`)  
- **Query Parameters:**  
  - `pageNo` (integer, e.g., `1`)  
  - `rowPerPage` (integer, e.g., `10`)  
- **Response:** `200 OK`

### 7.5 `GET /api/v1/SalesInvoice/:id`

Retrieve a sales invoice by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `16`)  
- **Response:** `200 OK`

### 7.6 `DELETE /api/v1/SalesInvoice/:id`

Delete a sales invoice by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, e.g., `14`)  
- **Response:** `200 OK`

---

## 8\. Tax (`/api/v1/Tax`)

### 8.1 `GET /api/v1/Tax`

Retrieve all tax configurations.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 8.2 `POST /api/v1/Tax`

Create a tax configuration.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": "<integer>",
  "code": "<string>",
  "name": "<string>",
  "remarks": "<string>",
  "displayName": "<string>",
  "rate": "<double>"
}
```

- **Response:** `200 OK`

### 8.3 `PUT /api/v1/Tax`

Update a tax configuration.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:** Same schema as `POST /api/v1/Tax`.  
- **Response:** `200 OK`

### 8.4 `GET /api/v1/Tax/:id`

Retrieve a tax configuration by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, integer, `<integer>`)  
- **Response:** `200 OK`

### 8.5 `DELETE /api/v1/Tax/:id`

Delete a tax configuration by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, integer, `<integer>`)  
- **Response:** `200 OK`

---

## 9\. User (`/api/v1/User`)

### 9.1 `GET /api/v1/User`

Retrieve all users.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 9.2 `POST /api/v1/User`

Create a new user.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": "<integer>",
  "userName": "<string>",
  "name": "<string>",
  "address": "<string>",
  "phoneNo": "<string>",
  "email": "<string>",
  "role": "<string>",
  "password": "<string>"
}
```

- **Response:** `200 OK`

### 9.3 `PUT /api/v1/User`

Update an existing user.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:** Same schema as `POST /api/v1/User`.  
- **Response:** `200 OK`

### 9.4 `GET /api/v1/User/:id`

Retrieve a single user by ID.

- **Auth:** Bearer (`{{Token}}`)  
- **Path Variables:** `id` (required, integer, `<integer>`)  
- **Response:** `200 OK`

### 9.5 `POST /api/v1/user/login`

Authenticate a user and store the JWT token in `Token`.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "userName": "SanjitaPau",
  "password": "Qazwsx@123",
  "email": "string"
}
```

- **Response:** `200 OK`

### 9.6 `POST /api/v1/User/Login/Guest`

Log in as a guest user.

- **Auth:** Bearer (`{{Token}}`)  
- **Response:** `200 OK`

### 9.7 `PUT /api/v1/User/UpdatePassword`

Update a user's password.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:** `Content-Type: application/json`  
- **Request Body:**

```json
{
  "id": "<integer>",
  "oldPassword": "<string>",
  "newPassword": "<string>"
}
```

- **Response:** `200 OK`

---

## 10\. Utility (`/api/Utility`)

### 10.1 `POST /api/Utility/ToXML`

Convert a JSON payload to XML.

- **Auth:** Bearer (`{{Token}}`)  
- **Headers:**  
  - `x-api-version: <string>`  
  - `Content-Type: application/json`  
- **Query Parameters:**  
  - `api-version` (string, `<string>`)  
- **Request Body:** `{}`  
- **Response:** `200 OK`