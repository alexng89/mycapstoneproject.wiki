# Retail Investing
**User Story Title**: Portfolio management for retail investors  
**Priority**: [TBD1]  
**Level of Effort (LOE) Estimate**: [TBD1loe]  

**As a retail investor**,
**I want to** buy stocks and also want to know how to diversify/rebalance my portfolio, 
**so that I** am not taking inefficient/excessive risks in my portfolio

**AC**
**Given** a data input (csv/excel/json/any data format) that contains my existing portfolio position (e.g. ticker name and number of shares etc.),
**When** I choose a liquid ETF that can be used to rebalance my portfolio,
**Then** the app tells me how much of the chosen ETF I should purchase or sell to rebalance my portfolio


# Data Procurement
**User Story Title**: Data for computing portfolio attributes  
**Priority**: [TBD2]  
**Level of Effort (LOE) Estimate**: [TBD2loe]  

**As a data analyst**,
**I want to** build an app to scrape data from a pricing source (e.g. Yahoo finance), 
**so that I** can compute attributes of my portfolio using using the pricing data

**Given** a list of tickers,
**When** list and existing position is confirmed,
**Then** app scrapes the historical price data from pricing source (e.g. Yahoo finance)


# Data Storage
**User Story Title**: Data storage solutions  
**Priority**: [TBD3]  
**Level of Effort (LOE) Estimate**: [TBD3loe]  

**As a data architect**, 
**I want to** have the data stored, 
**so that I** can have data from which to calculate my current portfolio attributes

**Given** a simple storage solution (e.g. cloud storage/csv file etc.),
**When** user accesses the storage solution,
**Then** raw data is available


# Portfolio Analysis
**User Story Title**: Analyze portfolio attributes  
**Priority**: [TBD4]  
**Level of Effort (LOE) Estimate**: [TBD4loe]  

**As a portfolio analyst**, 
**I want to** calculate the existing attributes of my portfolio, 
**so that I** can see what my portfolio risk profile is

**Given** a simple browser,
**When** data analysis is complete,
**Then** portfolio attributes (e.g. return and risk profile) is available to the user


# Portfolio Visualization
**User Story Title**: Visualize portfolio attributes  
**Priority**: [TBD5]  
**Level of Effort (LOE) Estimate**: [TBD5loe]  

**As a data scientist**, 
**I want to** represent the portfolio attributes visualized via a financial dashboard, 
**so that I** get a single snapshot of my entire portfolio (risk, returns, positions etc.)

**Given** a simple browser,
**When** data analysis is complete,
**Then** portfolio attributes (e.g. return and risk profile) are shown shown in a dashboard


# Portfolio Optimization
**User Story Title**: Optimize portfolio using liquid ETFs  
**Priority**: [TBD6]  
**Level of Effort (LOE) Estimate**: [TBD6loe]  

**As a financial advisor**, 
**I want to** run simulations to see how much of a liquid ETF I need to purchase, 
**so that I** can improve my portfolio risk/reward ratio

**Given** a simple web browser,
**When** simulation is complete,
**Then** it determines how much of a liquid ETF I will need to purchase to get the optimal results