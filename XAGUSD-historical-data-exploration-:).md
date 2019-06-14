## In the beginning
_Let's go to explore the XAGUSD historical data using the RANGE BREAK strategy . We want to find a strategy with high probability._

XAGUSD trading data from [www.forextester.com](http://www.forextester.com/data/datasources.html)

Start digging for gold ！


***


`import pandas as pd` 

`import numpy as np` 

`import matplotlib.pyplot as plt`

`import matplotlib.pyplot as plt`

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

**_Explore data analysis_**

`data.head()`

 	<TICKER>	<DTYYYYMMDD>	<TIME>	<OPEN>	<HIGH>	<LOW>	<CLOSE>	<VOL>
 	XAGUSD	20010102	230300	4.58	4.58	4.58	4.58	4
 	XAGUSD	20010102	230900	4.57	4.57	4.57	4.57	4
 	XAGUSD	20010102	235000	4.55	4.55	4.55	4.55	4
 	XAGUSD	20010103	300	4.55	4.55	4.55	4.55	4
 	XAGUSD	20010103	3300	4.55	4.55	4.55	4.55	4

`data.tail()`

		<TICKER>	<DTYYYYMMDD>	<TIME>	<OPEN>	<HIGH>	<LOW>	<CLOSE>	<VOL>
	3338606	XAGUSD	20190531	195600	14.56	14.56	14.56	14.56	4
	3338607	XAGUSD	20190531	195700	14.56	14.56	14.56	14.56	4
	3338608	XAGUSD	20190531	195800	14.56	14.56	14.56	14.56	4
	3338609	XAGUSD	20190531	195900	14.56	14.56	14.56	14.56	4
	3338610	XAGUSD	20190531	200000	14.56	14.56	14.56	14.56	4

`data.describe()`

		<DTYYYYMMDD>	<TIME>	<OPEN>	<HIGH>	<LOW>	<CLOSE>	<VOL>
	count	3.338611e+06	3.338611e+06	3.338611e+06	3.338611e+06	3.338611e+06	3.338611e+06	3338611.0
	mean	2.012494e+07	1.163403e+05	1.928783e+01	1.929101e+01	1.928465e+01	1.928783e+01	4.0
	std	4.308698e+04	6.426766e+04	8.081078e+00	8.083615e+00	8.078514e+00	8.081077e+00	0.0
	min	2.001010e+07	0.000000e+00	4.030000e+00	4.030000e+00	4.030000e+00	4.030000e+00	4.0
	25%	2.009112e+07	6.360000e+04	1.470000e+01	1.470000e+01	1.470000e+01	1.470000e+01	4.0
	50%	2.012122e+07	1.218000e+05	1.693000e+01	1.693000e+01	1.693000e+01	1.693000e+01	4.0
	75%	2.016100e+07	1.652000e+05	2.177000e+01	2.178000e+01	2.177000e+01	2.177000e+01	4.0
	max	2.019053e+07	2.359000e+05	4.969000e+01	4.978000e+01	4.954000e+01	4.964000e+01	4.0

**_There are seven columns name:  'yyyy-mm-dd','time','open','high','low','close' and 'volume'. We've got one minute of graph data change information every day._**

***

## Now let's talking about the RangeBreak strategy

what's the RangeBreak ?

RangeBreak is a trade strategy  :

* _Upper track = opening price + (yesterday's highest price - yesterday's lowest price) ×N_

* _Lower track = opening price - (yesterday's highest price - yesterday's lowest price) ×N_

* _Buy when the price breaks the upper track and sell when the price breaks the lower track._

_**It sounds like a very sample game . Do you wanna play the game with me ? If you will feel irritable and boring in the end of the game , The only thing you can do is hold on and keep your mind .**_

Now you might be wondering how can you test this strategy against historical data 