# User Stories
## Landing Page
* As a logged out user, I should be able to view the landing page.
    * When on the `/` page:
        * I can create a new profile.
        * I can log into an existing profile.
        * I can can search and view stocks.
## Viewing Profile
* As a logged in user, I should be able to view my profile page.
    * When on the `/` page:
        * I can view my portfolios.
        * I can view my watchlist.
        * I can view my previous transactions.
        * I can create new orders.
## Viewing Stock Details
* As a logged in or logged out user, I should be able to view a selected stock
    * When viewing the `/stocks/:symb` page:
        * If I am not logged in I should only be able to view the stock.
        * If I am logged: 
            * I should be able to purchase the stock.
            * If I already own the stock I should be able to update the amount (buy more stock).
            * If I already own the stock I should be able to sell (delete) an amount. 
## Viewing Portfolio
* As a logged in user, I should be able to view my portfolio.
    * When on the `/portfolios` page:
        * I should be able to create a new portfolio.
        * I should be able to update my portfolio (add money).
        * I should be able to delete my portfolio (sell all stocks)
