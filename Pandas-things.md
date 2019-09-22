This is just a munch of miscellaneous tricks that keep slipping out of my mind.

#### iloc for numerical row reference
Using a numerical index to set or get a value in a row in a DataFrame:<br>
`dataframe.iloc[row_number, dataframe.columns.get_loc('the_column_name')] = new_value`
<br> or <br> 
`value = dataframe.iloc[row_number, dataframe.columns.get_loc('the_column_name')]`


