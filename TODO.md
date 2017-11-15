# Simple query
Need to get a basic SELECT-FROM-WHERE query to work: single SELECT attribute, single FROM table, single string equals statement in WHERE.

Example:

    SELECT Name FROM BostonMarathon2017 WHERE Country = KEN

The code is currently constructed such that a user query (like above) is entered as a string, then parsed into a dictionary of lists for use in the program. The lists are intentional: that's how to handled multiple select, from, etc., terms

    query_dict['SELECT'] = ['Name']
    query_dict['FROM'] = ['BostonMarathon2017']
    query_dict['WHERE']['Subject'] = ['Country']
    query_dict['WHERE']['Verb'] = ['=']
    query_dict['WHERE']['Object'] = ['KEN']