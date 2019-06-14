## In the beginning
_Let's go to explore the XAGUSD historical data using the RANGE BREAK strategy . We want to find a strategy with high probability._

XAGUSD trading data from [www.forextester.com](http://www.forextester.com/data/datasources.html)

Start digging for gold ！


***


`import pandas as pd` 

`import numpy as np` 

`data=pd.read_table(r'C:\Users\Administrator\XAGUSD\XAGUSD.txt',sep=',')` 

`data.info()` 

	 <class 'pandas.core.frame.DataFrame'>
	 RangeIndex: 3338611 entries, 0 to 3338610
	 Data columns (total 8 columns):
	 <TICKER>        object
	 <DTYYYYMMDD>    int64
	 <TIME>          int64
	 <OPEN>          float64
	 <HIGH>          float64
	 <LOW>           float64
	 <CLOSE>         float64
	 <VOL>           int64
	 dtypes: float64(4), int64(3), object(1)
	 memory usage: 203.8+ MB

`#explore data analysis ` 

`data.head()`

 	<TICKER>	<DTYYYYMMDD>	<TIME>	<OPEN>	<HIGH>	<LOW>	<CLOSE>	<VOL>
 	XAGUSD	20010102	230300	4.58	4.58	4.58	4.58	4
 	XAGUSD	20010102	230900	4.57	4.57	4.57	4.57	4
 	XAGUSD	20010102	235000	4.55	4.55	4.55	4.55	4
 	XAGUSD	20010103	300	4.55	4.55	4.55	4.55	4
 	XAGUSD	20010103	3300	4.55	4.55	4.55	4.55	4

