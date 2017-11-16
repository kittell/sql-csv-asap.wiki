# Multiple tables
Currently the code only handles a query against a single table--fix that.

This will affect:
* need a for loop to account for table reads (this might already be in there)
* for grabbing attributes, need to consider TABLE.ATTRIBUTE