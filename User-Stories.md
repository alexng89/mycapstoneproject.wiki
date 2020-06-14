# Understanding The User [USER-100]
**User Story Title**: Getting user inputs  
**Priority**: [TBD1]  
**Level of Effort (LOE) Estimate**: [TBD1loe]  

**As a retail investor**,
**I want to** be able to enter my current portfolio positions (ticker and number of shares), 
**so that I** can see a snapshot of my portfolio, as well as the changes I need to make using a liquid ETF proxy.  

**Given** a simple browser,
**When** tickers and number of shares are entered,
**Then** app shows my portfolio snapshot and the changes I need to make.

# Data Procurement [DATA_PROC-200]
**User Story Title**: Data for computing portfolio attributes  
**Priority**: [TBD2]  
**Level of Effort (LOE) Estimate**: [TBD2loe]  

**As a data analyst**,
**I want to** build an app to scrape data from a pricing source (e.g. Yahoo finance), 
**so that I** can compute attributes of the portfolio using the pricing data

**Given** a list of tickers,
**When** list and existing position is confirmed,
**Then** app scrapes the historical price data from pricing source (e.g. Yahoo finance)


# Data Storage [DATA_STORE-300]
**User Story Title**: Data storage solutions  
**Priority**: [TBD3]  
**Level of Effort (LOE) Estimate**: [TBD3loe]  

**As a data architect**, 
**I want to** have the data stored, 
**so that I** can have data from which to calculate my current portfolio attributes

**Given** a simple storage solution (e.g. cloud storage/csv file etc.),
**When** user accesses the storage solution,
**Then** raw data is available


# Portfolio Analysis [PORT_ANZ-400]
**User Story Title**: Analyze portfolio attributes  
**Priority**: [TBD4]  
**Level of Effort (LOE) Estimate**: [TBD4loe]  

**As a portfolio analyst**, 
**I want to** calculate the existing attributes of my portfolio, 
**so that I** can see what my portfolio risk profile is

**Given** a simple browser,
**When** data analysis is complete,
**Then** portfolio attributes (e.g. return and risk profile) is available to the user


# Portfolio Visualization [PORT_VIZ-500]
**User Story Title**: Visualize portfolio attributes  
**Priority**: [TBD5]  
**Level of Effort (LOE) Estimate**: [TBD5loe]  

**As a data scientist**, 
**I want to** represent the portfolio attributes visualized via a financial dashboard, 
**so that I** get a single snapshot of my entire portfolio (risk, returns, positions etc.)

**Given** a simple browser,
**When** data analysis is complete,
**Then** portfolio attributes (e.g. return and risk profile) are shown shown in a dashboard


# Portfolio Optimization [PORT_OPT-600]
**User Story Title**: Optimize portfolio using liquid ETFs  
**Priority**: [TBD6]  
**Level of Effort (LOE) Estimate**: [TBD6loe]  

**As a financial advisor**, 
**I want to** run simulations to see how much of a liquid ETF I need to purchase, 
**so that I** can improve my portfolio risk/reward ratio

**Given** a simple web browser,
**When** simulation is complete,
**Then** it determines how much of a liquid ETF I will need to purchase to get the optimal results