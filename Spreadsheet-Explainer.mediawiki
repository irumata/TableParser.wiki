'''
{
  "Orientation": bool,
  "Index rows":  [ [ int .. ] ] #list of lists of ints. Each list is set of index rows
  "columns types { int:string }  # index:python type name ("date", "int","float", "skip" for skipping columns) }
  "mistake fix"[
    {  "row": int,
       "column": int,
       "new value": object,
       "old value":object,
       "probability":float,
       "user approve":bool,
       "comment":bool    
    } ...
  ]
}
'''


 list of lists ,
  "isAlive": true,
  "age": 27,
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "state": "NY",
    "postalCode": "10021-3100"
  },
  "phoneNumbers": [
    {
      "type": "home",
      "number": "212 555-1234"
    },
    {
      "type": "office",
      "number": "646 555-4567"
    }
  ],
  "children": [],
  "spouse": null
}