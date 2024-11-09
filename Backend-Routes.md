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


## Stock Details

### Get Stock Details

Returns stock details.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/stocks/:symb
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
  * Route path: /api/stocks/:symb
  * Body: 
   
   ```json
    {
      "portfolio_id": "1",
      "stock": "AAPL",
      "action": "buy",
      "amount": 0.0005,
      "price": 231.41,
      "date_purchased": "2024-10-25"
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
* Require proper authorization: Stock must belong to the current user
* Request
  * Method: PUT
  * Route path: api/stocks/:symb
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
  * Route path: api/stocks/:symb
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Stock sold"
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
# Watchlist API Endpoints

### View Watchlist Stocks

Description.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/watchlist
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Watchlist": [
            {
                "id": 1,
                "stock": "AAPL"
            },
            {
                "id": 2,
                "stock": "GOOG"
            },
            {
                "id": 3,
                "stock": "TESLA"
            },
        ]
    }
    ```

# Watchlist API Endpoints

### View Watchlists

Description.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/watchlists
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Watchlists": [
        {
          "id": 1,
          "user_id": 1,
          "name": "Hot Stocks",
          "WatchlistStocks": [
            {
              "id": 1,
              "stock": "TSLA",
              "value": 24.31
            },
            {
              "id": 2,
              "stock": "NVDA",
              "value": -1.25
            },
            {
              "id": 3,
              "stock": "DJT",
              "value": 4.21
            },
          ]
        },
        {
          "id": 2,
          "user_id": 1,
          "name": "Maybe Stocks",
          "WatchlistStocks": [
            {
              "id": 4,
              "stock": "LCID",
              "value": -0.01
            },
            {
              "id": 5,
              "stock": "PLTR",
              "value": 2.51
            },
            {
              "id": 6,
              "stock": "SOFI",
              "value": 1.11
            },
          ]
        },
      ]
    }
    ```

### View Watchlist by ID

Description.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/watchlists/:watchlist_id
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "name": "Hot Stocks",
      "WatchlistStocks": [
        {
          "id": 1,
          "stock": "TSLA",
          "value": 24.31
        },
        {
          "id": 2,
          "stock": "NVDA",
          "value": -1.25
        },
        {
          "id": 3,
          "stock": "DJT",
          "value": 4.21
        },
      ]
    }
    ```

  * Error Response: Can't find watchlist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Watchlist couldn't be found"
    }
    ```
### Create Watchlist

Description.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/watchlists
  * Headers:
    * Content-Type: application/json
  * Body: 
  
    ```json
    {
      "name": "New Stocks"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 3,
      "user_id": 1,
      "name": "New Stocks",
      "WatchlistStocks": []
    }
    ```

* Error Response: watchlist already exists
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Watchlist already exists"
    }
    ```


### Edit Watchlist

Description.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: /api/watchlists/:watchlist_id
  * Headers:
    * Content-Type: application/json
  * Body: 
  
    ```json
    {
      "name": "Old Stocks"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 3,
      "user_id": 1,
      "name": "Old Stocks",
      "WatchlistStocks": []
    }
    ```

* Error Response: Can't find watchlist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Watchlist couldn't be found"
    }
    ```
    

### Remove Stock From Watchlist

Description.

* Require Authentication: true
* Request
  * Method: DELETE
  * Route path: /api/watchlists/:watchlist_id
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete successful"
    }
    ```

* Error Response: Can't find stock on watchlist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Watchlist stock couldn't be found"
    }
    ```

### Add Stock to Watchlist

Description.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/watchlists/:watchlist_id/stocks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "stock": "INTC",
      "value": -0.03
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Watchlist": [
            {
                "id": 1,
                "stock": "AAPL"
            },
            {
                "id": 2,
                "stock": "GOOG"
            },
            {
                "id": 3,
                "stock": "TESLA"
            },
            {
                "id": 4,
                "stock": "GME"
            },
            {
                "id": 7,
                "stock": "INTC",
                "value": -0.03
            },
        ]
    }
    ```

* Error Response: Stock already exists on watchlist
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Stock already on watchlist"
    }
    ```

### Remove Stock From Watchlist

Description.

* Require Authentication: true
* Request
  * Method: DELETE
  * Route path: /api/watchlist/:watchlist_id/stocks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "stock": "TESLA",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Watchlist": [
            {
                "id": 1,
                "stock": "AAPL"
            },
            {
                "id": 2,
                "stock": "GOOG"
            },
            {
                "id": 4,
                "stock": "GME"
            },
            {
                "id": 7,
                "stock": "INTC",
                "value": -0.03
            },
        ]
    }
    ```

* Error Response: Can't find stock on watchlist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Watchlist stock couldn't be found"
    }
    ```

# Transaction API Endpoints

### View Transaction History

Description.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/transactions
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Transactions": [
            {
                "id": 1,
                "portfolioID": 1,
                "stock": "GME",
                "action": "buy",
                "amount": 12,
                "price": 7.51,
                "DateCreated": "2024-10-30T11:15:00.000Z"
            },
            {
                "id": 2,
                "portfolioID": 1,
                "stock": "GME",
                "action": "sell",
                "amount": 6,
                "price": 9.26,
                "DateCreated": "2024-10-30T15:30:00.000Z"
            },
        ]
    }
    ```

# Orders API Endpoints

### View Stock Orders

Description.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/orders
  * Headers:
    * Content-Type: application/json
  * Body: None

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Orders": [
        {
          "id": 1,
          "stock": "TESLA",
          "action": "buy",
          "amount": 1,
          "datetime": "2024-10-30T15:30:00.000Z",
          "repeat": 6.048e+8 //week in milliseconds
        },
      ]
    }
    ```

### Create Stock Order

Description.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/orders
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "stock": "GME",
        "amount": 2.5,
        "dateTime": "2024-11-02T19:48:00.000Z",
        "repeat": null
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "stock": "GME",
      "action": "buy",
      "amount": 2.5,
      "time": "2024-11-02T19:48:00.000Z",
      "repeat": null
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Bad Request", 
        "errors": {
            "stock": "GME",
            "action": "Value needs to be buy or sell",
            "amount": "Amount cannot be negative",
            "time": "Time must include year, month, day, hour and minutes",
            "repeat": "Value cannot be negative"
        }
    }
    ```

### Edit Stock Order

Description.

* Require Authentication: true
* Request
  * Method: PUT
  * Route path: /api/orders
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "orderId": 4,
        "stock": "GME",
        "amount": 2.5,
        "dateTime": "2024-11-05T17:30:00.000Z",
        "repeat": null
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "stock": "GME",
      "action": "buy",
      "amount": 2.5,
      "time": "2024-11-05T17:30:00.000Z",
      "repeat": "Null"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Bad Request", 
        "errors": {
            "stock": "GME",
            "action": "Value needs to be buy or sell",
            "amount": "Amount cannot be negative",
            "time": "Time must include year, month, day, hour and minutes",
            "repeat": "Value cannot be negative"
        }
    }
    ```

* Error Response: Order cannot be found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Order not found"
    }
    ```

### Delete Stock Order

Description.

* Require Authentication: true
* Request
  * Method: DELETE
  * Route path: /api/orders
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "orderId": 4
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete Successful"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Order not found"
    }
    ```