## Stock Details

### Get Stock Details

Returns stock details.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /stocks/:symb
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "OK",
        "from": "2024-10-25",
        "symbol": "AAPL",
        "open": 229.74,
        "high": 233.22,
        "low": 229.57,
        "close": 231.41,
        "volume": 36791251,
        "afterHours": 230.86,
        "preMarket": 229.13
    }
    ```
* Error response: Couldn't find a Stock with the specified symbol
* Status Code: 200
* Headers:
  * Content-Type: application/json
* Body:

    ```json
    {
        "status": "NOT_FOUND",
        "request_id": "1970bedf3c4231114c23966e167eda73",
        "message": "Data not found."
    }
    ```

### Purchase Stocks

Add stock to the user's portfolio

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /stocks/:symb
  * Body: 
   
   ```json
    {
      "portfolio_id": "1",
      "stock": "AAPL",
      "action": "buy",
      "amount": 0.0005,
      "price": 231.41,
      "date_created": "2024-10-25"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
   {
    "portfolio_id": 1,
    "user_id": 1,
    "money": 500.00
   }
  ```

* Error response: Couldn't find a Stock with the specified symbol
* Status Code: 200
* Headers:
  * Content-Type: application/json
* Body:

    ```json
    {
        "status": "NOT_FOUND",
        "request_id": "1970bedf3c4231114c23966e167eda73",
        "message": "Data not found."
    }
    ```

### Update amount of Stocks

Add stock to the user's portfolio

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: PUT
  * Route path: /stocks/:symb
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "portfolio_id": "1",
      "stock": "AAPL",
      "action": "buy",
      "amount": 0.0005,
      "price": 231.41,
      "date_created:" "2024-10-25"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "portfolio_id": 1,
    "user_id": 1,
    "money": 500.00
    }
    ```

* Error response: Couldn't find a Stock with the specified symbol
* Status Code: 200
* Headers:
  * Content-Type: application/json
* Body:

    ```json
    {
        "status": "NOT_FOUND",
        "request_id": "1970bedf3c4231114c23966e167eda73",
        "message": "Data not found."
    }
    ```

### Sell a Stock

Deletes a stock from your portfolio

* Require Authentication: true
* Require proper authorization: user must own current stock
* Request
  * Method: DELETE
  * Route path: /stocks/:symb
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Stock deleted"
    }
    ```

* Error response: Couldn't find a Stock with the specified symbol
* Status Code: 200
* Headers:
  * Content-Type: application/json
* Body:

    ```json
    {
        "status": "NOT_FOUND",
        "request_id": "1970bedf3c4231114c23966e167eda73",
        "message": "Data not found."
    }
    ```
# Portfolio Feature API Endpoints

## Authentication/Authorization Requirements

### Endpoints Requiring Authentication
All endpoints involving viewing, creating, updating, or deleting a portfolio require authentication.

**Error Response:**
- **Status Code:** 401
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Authentication required" }


### Endpoints Requiring Proper Authorization
Endpoints where a logged-in user does not have permission to modify or view another user’s portfolio.

**Error Response:**
- **Status Code:** 403
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  { "message": "Forbidden" }


## Endpoints

### Get the Current Portfolio
Returns the information about the current user's portfolio.

- **Require Authentication:** true

#### Request
- **Method:** `GET`
- **URL:** `/api/portfolio`
- **Body:** none

#### Successful Response
- **Status Code:** 200
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "portfolio": {
      "id": 1,
      "userId": 1,
      "balance": 10000.00,
      "assets": [
        {
          "symbol": "AAPL",
          "shares": 10,
          "currentValue": 1500.00
        },
        {
          "symbol": "GOOGL",
          "shares": 5,
          "currentValue": 2500.00
        }
      ]
    }
  }


### Create a Portfolio
Allows a user to create a new portfolio.

- **Require Authentication:** true

#### Request
- **Method:** `POST`
- **URL:** `/api/portfolio`
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "initialBalance": 10000.00
  }


#### Successful Response
- **Status Code:** 200
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "portfolio": {
      "id": 1,
      "userId": 1,
      "balance": 10000.00,
      "assets": []
    }
  }


### Update Portfolio (Add Money)
Allows a user to add fake money to their portfolio.

- **Require Authentication:** true

#### Request
- **Method:** `PUT`
- **URL:** `/api/portfolio`
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "addAmount": 500.00
  }


#### Successful Response
- **Status Code:** 200
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "portfolio": {
      "id": 1,
      "userId": 1,
      "balance": 10500.00
    }
  }

### Delete Portfolio (Sell All Stocks)
Allows a user to delete their portfolio (selling all stocks).

- **Require Authentication:** true

#### Request
- **Method:** `DELETE`
- **URL:** `/api/portfolio`
- **Headers:** `Content-Type: application/json`
- **Body:** none



#### Successful Response
- **Status Code:** 200
- **Headers:** `Content-Type: application/json`
- **Body:**
  ```json
  {
    "message": "Portfolio deleted successfully"
  }


