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
