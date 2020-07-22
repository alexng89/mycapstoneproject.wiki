# Financial Dashboard  
**[PORT_VIZ-501]**  
Create a web-app that would show the respective components to the user. Build wire-frame for the web-app to incorporate the details below  

**[Update 14Jul20]** Completed indicative [wire-frame](https://github.com/alexng89/mycapstoneproject/wiki/Overall-Sprint-Planning#sprint-9); to work on web-app

# Portfolio Snapshot  
**[PORT_VIZ-502]**  
Create a table to show the snapshot:  
1. Ticker
2. Company/fund name
3. Number of shares
4. Latest price of each share
5. Latest $ value of position
6. Periodic returns: 1D, 1M, 3M, 6M, 1Y

**[Update 27Jun20]** Completed this task, removed Company/Fund name requirement

# Portfolio Benchmarking  
**[PORT_VIZ-503]**  
Create a table to show the portfolio snapshot:  
1. Changes in total returns of portfolio: 1D, 1M, 3M, 6M, 1Y
2. Changes in total returns of the benchmark index (SPY ETF): 1D, 1M, 3M, 6M, 1Y
3. Changes in volatility of portfolio: 1D, 1M, 3M, 6M, 1Y
4. Changes in volatility of the benchmark index (SPY ETF): 1D, 1M, 3M, 6M, 1Y  

**[Update 22Jul20]** Completed this task, but dropped changes in volatility requirements in snapshot  
**[Update 22Jul20]** Daily volatility of returns is calculated for later use  

# Portfolio Visualization  
**[PORT_VIZ-504]**  
Show two line charts:
1. 1Y cumulative total returns time series of portfolio vs benchmark index (SPY ETF)
2. Historical rolling 3M realized volatility of the portfolio vs benchmark (last 1Y)  

**[Update 12Jul20]** Changed the 1Y cumulative total returns time series to begin from start date chosen by user  
**[Update 12Jul20]** Data is available now, create the charts in dashboard    
**[Update 22Jul20]** Dropped volatility requirement   

# Efficient Frontier  
**[PORT_VIZ-505]**  
Show chart of efficient frontier derived from Monte Carlo simulation
1. Indicate where current portfolio is on the frontier
2. Indicate where optimal portfolio is on the frontier

# Portfolio Conclusion  
**[PORT_VIZ-506]**  
Show simulation outputs and conclude how much of the liquid proxy ETF that the user would need to buy/sell in order to get the current portfolio to the recommended portfolio
