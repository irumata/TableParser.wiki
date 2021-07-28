Table parser scans your Excel file to recognize appropriate columns, theirs names and types.
On each step system asks user to confirm theirs auto recognition

Algorithm description.

1. Orientation recognition.
In order to recognize orientation we use two points
* a) longest side (horizontal or vertical)
* b) Possible index row or index columns. Index is increasing number (0),1,2,3,4 or increasing dates.
* c) On right oriention after types recognition we expect to got less errrors on parsing to column type.

   If recognized oriention is horizontal, than we rotate table to 90 degrees in order to got vertical table.


2. Column names recognition
Heading columns - we define these columns as orthogonal to main direction row/column, which contain text values, which differ with other values in column.
Algorithm prefer to detect columns names on top or after blanking rows.

3. Column type detect
System detects column type as type of more than 50% of cells

4. Mistake fix
System tries to fix common handmade mistake. System iteratively applies different mistake fixer and collect theirs fix to suggest to user. 

5. Apply data changes to data in order to got pandas dataframe

 


