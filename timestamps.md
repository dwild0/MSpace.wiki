# Timestamps

This refers to all kind of timestamps in the .csv files, appearing in this repository.  
Where 
- timestamp_prod_start
- timestamp_start
- timestamp_prod_end
- timestamp_end   

are the most common ones.  
The timestamps are by standard from *string* datatype. I tried converting them to [datetime objects](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html) in earlier stages of this project. 
This works fine and has the advantage, of allowing computations with timestamps. 
But the biggest disadvantage and the reason, this is, by now, not done anymore, is that it doesn't allow them to be transferred to the arangoDB database, cause the documents there are .json files   