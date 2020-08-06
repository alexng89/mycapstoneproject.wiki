# Daily Total Returns  
**[PORT_ANZ-401]**  
From the excel output file, calculate the daily total returns time series for each ticker, and append the daily time series data back to the excel output file.  

Daily Total Returns = (Price<sub>t</sub> - Price<sub>t-1</sub>) / Price<sub>t-1</sub>  

**[Update 27Jun20]** Changed Daily Total Returns to (Price<sub>t</sub> / Price<sub>t-1</sub>))-1 - calculated using pandas pct_change()  
**[Update 27Jun20]** Processed and merged into a new csv file (keeping raw data and processed data separate)  
**[Update 28Jul20]** Done away with csv storage solution; data stored in memory for processing (hidden div)  
**[Update 3Aug20]** Used hidden div storage to pass data to visualization page

# Daily Realized Volatility  
**[PORT_ANZ-402]**  
From the excel output file, calculate the daily 3M realized volatility time series for each ticker, and append the daily time series data back to the excel output file.  

Daily 3M Realized Volatility = standard deviation of rolling 3M daily returns  

**[Update 27Jun20]** Processed and merged into a new csv file (keeping raw data and processed data separate)  
**[Update 28Jul20]** Done away with csv storage solution; data stored in memory for processing (hidden div)  
**[Update 3Aug20]** Used hidden div storage to pass data to visualization page


