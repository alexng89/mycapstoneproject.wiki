# Daily Total Returns  
**[PORT_ANZ-401]**  
From the excel output file, calculate the daily total returns time series for each ticker, and append the daily time series data back to the excel output file.  

Daily Total Returns = ln(Price<sub>t</sub> / Price<sub>t-1</sub>)  

**[Update 27Jun20]** Changed Daily Total Returns to (Price<sub>t</sub> / Price<sub>t-1</sub>))-1 - calculated using pandas pct_change()  
**[Update 27Jun20]** Processed and merged into a new csv file (keeping raw data and processed data separate)

# Daily Realized Volatility  
**[PORT_ANZ-402]**  
From the excel output file, calculate the daily 3M realized volatility time series for each ticker, and append the daily time series data back to the excel output file.  

Daily 3M Realized Volatility = standard deviation of rolling 3M daily returns  

**[Update 27Jun20]** Processed and merged into a new csv file (keeping raw data and processed data separate)

# Portfolio Cumulative Total Returns  
**[PORT_ANZ-403]**  
From the excel output file, calculate the weighted-average price of the portfolio using the weights of each ticker and their individual historical price series. From this weighted-average price, calculate the total returns series for the portfolio, indexed to 0. Append the portfolio cumulative time series data back to the excel output file.  

**[Update 12Jul20]** Cumulative total returns series calculated, and appended to processed data file

# Benchmark/Liquid ETF Proxy Cumulative Total Returns 
**[PORT_ANZ-404]**  
From the excel output file, calculate the total returns series for the benchmark and liquid ETF proxy, indexed to 0. Append these cumulative time series data back to the excel output file.  

**[Update 12Jul20]** Cumulative total returns series calculated, and appended to processed data file


  