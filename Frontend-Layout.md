# Layout

## Home Page '/'
- Nav Bar w/ Login, Signup, and Stock Search Bar
- Welcome message
- Large Image

## Profile Page '/current/'
- Nav Bar w/ Logout, and Stock Search Bar
- Displays Portfolios, Transactions, and Watchlist
- Clicking on Portfolio will take you to Portfolio Page
- Clicking on Transactions will take you to Transactions Page
- Clicking an Individual Stock on your Watchlist takes you to that Stock's Page

## Portfolio Page '/current/portfolios/:portfolio_id'
- Displays individual Portfolio information
- Displays Stocks owned along with shares (dollar value)
- Displays amount of cash on hand
- Gives option to create new Portfolio
- Gives option to sell individual stocks (delete stock) or all stock (delete portfolio)

## Transactions Page '/current/transactions'
- Displays Transaction history (Paginated list)
- Clicking on individual transaction creates Modal displaying transaction info. 

## Stock Page '/stocks/:symbol'
- Displays Stock Name and Price and percent change from previous close
- Displays chart showing price change across user selected dates (default one week)
- Displays stock details
- Possibly displays company info (Maybe a function to translate stock symbol to company name and get company info)
- Displays options to purchase stock and/or add to watchlist

## Watchlist
- Displayed on (all pages possibly) at least Profile page
- Displays name, price, and percent change from previous day for each stock on list. 

**Will have to create functions to fetch stock values across multiple dates**