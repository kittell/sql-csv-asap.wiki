# Program overview
## Outer loop
The outer loop prompts the user for inputs, validates the input, executes the input, and returns to the prompt.

## Execute user command
At the prompt, the user can enter the following commands:
* **query:** go to "query >" prompt to enter SQL query
* **help:** list functions available for use
* **quit:** quit the program
* **show tables:** show available tables in /tables
* **show attributes in [table]:** show available attributes in a selected table

## Query
How to write a query:
SELECT [attributes] FROM [tables] WHERE [conditions]