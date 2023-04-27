# JOLT (JSON to JSON transformer)
* Jolt is an open-source, JSON-to-JSON transformation library.
* JOLT is a language used for the transformation of JSONs. It uses the following basic structure:
```
[ 
  { 
    "operation": "", 
    "spec": { 
        
    } 
  } 
]
```
"operations": defines the type of transformation that will be applied.  
"spec": field where to put the transformation  
"[]": the JOLT basic structure is also a JSON: therefore, we can chain multiple operations inside the list.  

## Advantages
* Jolt performs delarative transformations rather than imperative transformations.
* It minimizes java code changes as most of the work is done using transformations.
* It uses tree data structure, thstas why its speed is faster.
* It is open source and scalable.

## Disadvantages 
* Transformations are not streaming transformations. JSON files are kept in memory.
* Large JSON have to be split up and then have to process individually.
* More load on Garbage collector.

## Operations

### Shift:
* Shift operation is used to shift the position of fields within the JSON data.
* It takes a specification of how the input should be shifted and returns the shifted output. The specification is defined in the form of a JSON object, where keys represent the fields to be shifted and values represent the new location of those fields.
* The Shift operation is mainly used to reorder or restructure the JSON data.
* The structure is summarized into browsing up to the variable or Json object that is intended to change the structure, place : (colon) and between "" quotation marks, inform the object destination.  
```
Input:
{
  "body": {
    "zip": "05350-000",
    "streetaddress": "Avenida Escola Politécnica",
    "neighbourhood": "Rio Pequeno",
    "city": "São Paulo",
    "state": "SP"
  },
  "client": {
    "code": 2,
    "name": "RODRIGO LARA",
    "email": "mail@digibee.com.br",
    "due_date": "2019-03-27"
  }
}
```
  
Spec:
```
[

  {
    "operation": "shift",
    "spec": {
      "client": {
        "code": "customer.id",
        "name": "customer.&",
        "email": "customer.email"
      },
      "body": {
        "*": "customer.address.&"
      }
    }
    }

]
```
  
Output:
```
{
  "customer" : {
    "id" : 2,
    "name" : "RODRIGO LARA",
    "email" : "mail@digibee.com.br",
    "address" : {
      "zip" : "05350-000",
      "streetaddress" : "Avenida Escola Politécnica",
      "neighbourhood" : "Rio Pequeno",
      "city" : "São Paulo",
      "state" : "SP"
    }
  }
}
```

### Default:
Default operation is used to provide default values for missing fields in the JSON data. It takes a specification of default values and returns the updated output with default values added. The specification is defined in the form of a JSON object, where keys represent the fields that need default values and values represent the default value to be added.  
Input:
```
{
     "counterTop": {
       "loaf1": {
         "type": "white"
       },
       "loaf2": {
         "type": "wheat"
       },
       "jar1": {
         "contents": "peanut butter"
       },
       "jar2": {
         "contents": "jelly"
       }
}
```
  
Spec:
```
 [
     {
       "operation": "default",
       "spec": {
         "counterTop": {
           "loaf1": {
             "slices": [
               "slice1",
               "slice2",
               "slice3",
               "slice4
             ]
           }
         }
       }
     }
   ]
 }
```
  
Output:
```
{
   "counterTop" : {
    "loaf1" : {
      "type" : "white",
       "slices" : [ "slice1", "slice2", "slice3", "slice4" ]
    },
    "loaf2" : {
      "type" : "wheat"
    },
    "jar1" : {
       "contents" : "peanut butter"
    },
    "jar2" : {
       "contents" : "jelly"
    }
  }
}
```

### Remove:
Remove operation is used to remove fields from the JSON data. It takes a specification of fields to be removed and returns the updated output with those fields removed. The specification is defined in the form of a JSON array, where each element represents the field to be removed.  
Input:
```
{
   "counterTop": {
    "loaf1": {
       "type": "white",
       "slices": "slice1"
    },
    "loaf2": {
       "type": "wheat"
    },
    "jar1": {
       "contents": "peanut butter"
    },
    "jar2": {
       "contents": "jelly"
    }
  }
}
```
  
Spec:
```
[
   {
      "operation": "remove",
     "spec": {
        "counterTop": {
          "loaf2": "",
          "jar1": ""
       }
     }
    }
]
```
  
Output:
```
{
   "counterTop" : {
    "loaf1" : {
      "type" : "white",
       "slices" : "slice1"
    },
    "jar2" : {
      "contents" : "jelly"
    }
  }
}
```
### Sort:
Sort operation is used to sort the fields of JSON data. It takes a specification of how the fields should be sorted and returns the updated output with sorted fields. The specification is defined in the form of a JSON object, where keys represent the fields to be sorted and values represent the order in which they should be sorted.  
  
Input:
```
{
   "counterTop": {
    "loaf1": {
       "type": "white",
       "slices": "slice1"
    },
    "jar2": {
       "contents": "JELLY"
    }
  }
}
```
  
Spec:
```
[
  {
     "operation": "sort"
    }
]
```
  
Output:
```
{
   "counterTop" : {
    "jar2" : {
       "contents" : "JELLY"
    },
    "loaf1" : {
       "slices" : "slice1",
      "type" : "white"
    }
  }
}
```

### Cardinality:
Cardinality operation is used to extract the number of elements in a JSON array or the number of fields in a JSON object. It takes no specification and returns a numeric value indicating the number of elements/fields.  
Input:
  
```
{
   "counterTop": {
    "loaf1": {
       "type": "white",
       "slices": [
         "slice1",
        "slice2",
         "slice3",
         "slice4"
      ]
    },
    "loaf2": {
       "type": "wheat"
    },
    "jar1": {
       "contents": "peanut butter"
    },
    "jar2": {
       "contents": "jelly"
    }
  }
}
```
Spec:
   
```
[
   {
      "operation": "cardinality",
     "spec": {
        "counterTop": {
          "loaf1": {
            "slices": "ONE" 
         }
       }
     }
    }
  ]
```  
Rem. The "ONE" instruction changes its list to an object with the first list element, while the "MANY" instruction changes a JSON object to a list.
  
Output:
```
{
   "counterTop" : {
    "loaf1" : {
      "type" : "white",
       "slices" : "slice1"
    },
    "loaf2" : {
      "type" : "wheat"
    },
    "jar1" : {
       "contents" : "peanut butter"
    },
    "jar2" : {
       "contents" : "jelly"
    }
  }
}
```

### Modify-default-beta:
Modify-default-beta operation is used to modify the values of the fields in the JSON data. It takes a specification of how the values should be modified and returns the updated output. The specification is defined in the form of a JSON object, where keys represent the fields to be modified and values represent the modification to be applied.

### Modify-overwrite-beta:
Modify-overwrite-beta operation is used to overwrite the values of the fields in the JSON data. It takes a specification of new values and returns the updated output with the new values overwritten. The specification is defined in the form of a JSON object, where keys represent the fields to be overwritten and values represent the new value to be applied.  
It allows using predefined functions at 'jolt' to change values and even the type of elements


## Wildcards
The great power of JOLT it's in the possibility of dealing with transformations in a dynamic way. For this, we use wildcards, which are specific characters allocated in different ways in our transformations, each one with a different function.  
One wildcard can have different functions depending on its use (LHS e RHS), in addition, we can combine different wildcards in the same transformation.

### &
* The "&" wildcard represents the root of the input JSON structure. It is used to reference the entire input JSON structure in transformation specifications.
* The "&" wildcard is often used in conjunction with other JOLT operators, such as the "flatten" operator, to manipulate the entire input JSON structure.
  
### *
* The "*" wildcard matches any key in a JSON object. It is used in transformation specifications to apply the same transformation to all keys in an object.
* The "*" wildcard can be used with other JOLT operators, such as the "default" operator, to set default values for all keys in an object.
* Can also be used with shift, remove, cardinality, modify-default-beta e modify-overwrite-beta
  
### @
* references the value of a field or object contained in the input JSON, but has different effects depending on its usage in LHS and RHS.  
We have a JSON containing isolated Product's information:
```
{
  "key": "code",
  "value": "123-ABC"
}
```
And we need to group them into a "product" object, relating the "key" field to the "value" field:
```
{
  "product": {
    "code": "123-ABC"
  }
}
```
Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]
```
* he use of @ in both LHS and RHS involves declaring the level at which we are seeking information and counting levels from level 1 onwards.
* In this case, the "key" field is on the same level as the "value" field, so we use the number 1.
* The usage of @ in LHS follows the same way as in RHS.
  
### $
* References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.
We have a input JSON containing product's data:
```
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
``` 
And we need a JSON to know what product information is being provided:
```
{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
``` 

Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
``` 
What we did was select all (*) the fields of the object "product", then take the name ($) of each one of them and assign them to a list named "product". 
That way we can get the name of each field and not their values.

   
### #
* If used in LHS, it has the function of entering values ​​manually in the output JSON.
* In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.  
We have an input JSON with Product information:
```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "weight": 25 
  } 
}
```
And we need a JSON that contains product name, value, weight and category information:
```
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "category": "CATEG-1", 
    "weight": 25 
  } 
}
```
However, the input JSON never provides category information, so we need to manually add this field:
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#DEFAULT-CATEGORY": "product.category"
      }
    }
  }
]
```
The value contained after the wildcard # will always be assigned to the field declared in the RHS, which in our case is the "category" field within the "product" object.
  
RHS Example: We have an input JSON containing a list of products:
```
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```
And we just need to change the name of the field "value" to "price":
```
{
  "products": [
    {
      "code": "PROD-A",
      "price": 10
    },
    {
      "code": "PROD-B",
      "price": 20
    }
  ]
}
``` 
Our transformation will be:
```
[
  {
    "operation": "shift",
    "spec": {
      "products": {                      <- level 2 
        "*": {                           <- level 1    
          "code": "products[#2].&",      <- level 0

          "value": "products[#2].price"  <- level 0 
        }
      }
    }
  }
] 
```
The use of # in RHS involves declaring the level at where we are seeking information. The declaration [#2] represents the creation of a list ([]) and that it must group (#) all the information that is found 2 levels above.  
We need this declaration in order to guarantee the correct grouping of each product with its respective "code" and "price"  
That is, in "code": "products [# 2]. &" We are taking the value from the "code" field and throwing it to another "code" field within a list named "products", and in "value": "products [# 2] .price" we take the value from the "value" field and throw it into a field named "price" within the same "products" list.
  
### |
It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.  
We have an input JSON containing customer data:
```
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```
And we need a JSON of the following structure:
```
{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```
However, in the input JSON, there is the possibility that the field "fullName" comes with the name "customerName", so we need the transformation to be prepared to recognize the two possibilities:
```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]
```

## Modify default beta functions :-
The "modify-default-beta" operation in JOLT is used to modify the value of a specified key in the input JSON structure. If the specified key is not present in the input JSON structure, the operation sets a default value for the key. The "modify-default-beta" operation uses the following functions:

### "default":
* The "default" function sets a default value for a specified key if the key is not present in the input JSON structure.
* The syntax for using the "default" function is as follows:
```
"<key>": {
  "default": <default_value>
}
```
* <key> is the key for which the default value should be set.
* <default_value> is the default value to be set for the key.

### "modify":
* The "modify" function is used to modify the value of a specified key in the input JSON structure.
* The syntax for using the "modify" function is as follows:
```
"<key>": {
  "modify": <modification_function>
}
```
* <key> is the key for which the value should be modified.
* <modification_function> is the function used to modify the value of the key. The modification function can be any JOLT function that accepts a single argument.

### "set":
* The "set" function is used to set the value of a specified key in the input JSON structure.
* The syntax for using the "set" function is as follows:
```
"<key>": {
  "set": <new_value>
}
```
* <key> is the key for which the value should be set.
* <new_value> is the new value to be set for the key.

### "remove":
* The "remove" function is used to remove a specified key from the input JSON structure.
* The syntax for using the "remove" function is as follows:
```
"<key>": {
  "remove": true
}
```
* <key> is the key to be removed from the input JSON structure.

### List Functions
* size :-returns what is the length of the array
* firstElement :- Pull individual data (first element) out of the array
* lastElement :- Pull individual data (last element) out of the array
* elementAt :- return element at specific index.
* sortedScores :- Sort the array.
  
example:-
input:-
```
{
  "scores" : [ 4, 2, 8, 7, 5 ]
}
```
spec:-
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      // what is the length of the scores array
      "numScores": "=size(@(1,scores))",
      //
      // Pull individual data out of the scores array
      "firstScore": "=firstElement(@(1,scores))",
      "lastScore": "=lastElement(@(1,scores))",
      //
      // Assuming that the scores array is always size of 5
      "scoreAtMidPoint": "=elementAt(@(1,scores),2)",
      // Sort the scores ascending
      "sortedScores": "=sort(@(1,scores))"    }
  }
]
```
output:-
```
{
  "scores" : [ 4, 2, 8, 7, 5 ],
  "numScores" : 5,
  "firstScore" : 4,
  "lastScore" : 5,
  "sortedScores" : [ 2, 4, 5, 7, 8 ]
}
```

### Math Functions
* intSum : return sum of int array.
* doubleSum : return sum of double array.
* avg : return average in double.
* sort: sort the array.
* min :- take two arguments and return minimum of them.
* max :- take two arguments and return maximum of them.
* abs :- return absolute value.
* divide :- take two arguments, lets say a and b and return a/b in double.
* divideAndRound :- take two arguments, lets say a and b and return a/b in round off integer.
  
input
```
{
  "intData": [
    2,
    7,
    5
  ],
  "doubleData": [
    0.25,
    1.5,
    1
  ],
  "a": 10,
  "b": 5,
  "c": 3,
  "negative": "-1.0"
}
```
spec
```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      //
      // Sums
      "sumIntData": "=intSum(@(1,intData))",
      "sumLongData": "=intSum(@(1,intData))", // same as intSum but returns a Java Long
      "sumDoubleData": "=doubleSum(@(1,doubleData))",
      //
      // Averages
      "avgIntData": "=avg(@(1,intData))", // note this returns a double
      "avgDoubleData": "=avg(@(1,doubleData))",
      //
      // Sort ascending
      "sortedIntScores": "=sort(@(1,intData))",
      //
      // Min, Max, Absolute Value
      "minAB": "=min(@(1,a),@(1,b))", // should be 5
      "maxAB": "=max(@(1,a),@(1,b))", // should be 10
      "abs": "=abs(@(1,negative))",
      //
      // Divide
      "aDivB": "=divide(@(1,a),@(1,b))",
      "aDivC": "=divide(@(1,a),@(1,c))", // will be 3.3333
      //
      // Divide and Round : decimal point to round to is first param
      "aDivCRounded4": "=divideAndRound(4,@(1,a),@(1,c))"
    }
  }
]
```
output
```
{
  "intData" : [ 2, 7, 5 ],
  "doubleData" : [ 0.25, 1.5, 1 ],
  "a" : 10,
  "b" : 5,
  "c" : 3,
  "negative" : "-1.0",
  "sumIntData" : 14,
  "sumLongData" : 14,
  "sumDoubleData" : 2.75,
  "avgIntData" : 4.666666666666667,
  "avgDoubleData" : 0.9166666666666666,
  "sortedIntScores" : [ 2, 5, 7 ],
  "minAB" : 5,
  "maxAB" : 10,
  "abs" : 1.0,
  "aDivB" : 2.0,
  "aDivC" : 3.3333333333333335,
  "aDivCRounded4" : 3.3333
}
```
### String Concatenation functions
* join : take two arguments (1st is character, 2nd is list) and join the array elemts together with a charater you provide.
* toUpper : convert string characters into upper case.
* toLower : convert string characters into lower case.
* concat : concate two strings.

input
```
{
  "x": [ 3, 2, 1, "go"  ],
  "small": "small",
  "BIG": "BIG",

  "people": [
    {
      "firstName": "Bob",
      "lastName": "Smith",
      "address": {
        "state": null
      }
    },
    {
      "firstName": "Sterling",
      "lastName": "Archer"
    }
  ]
}
```
spec:-
```
[
  {
    "operation": "modify-default-beta",
    "spec": {
      // String join the values in the array x, with a comma and a space
      "y": "=join(',',@(1,x))",
      "z": "=join(' ',@(1,x))",
      //
      // make small big, and make big small
      "small_toUpper": "=toUpper(@(1,small))",
      "BIG_toLower": "=toLower(@(1,BIG))",
      //
      // Here we are dealing with an array of people objects.
      // We want to build a fullName for them, and default them
      // to 'live' in Texas, only if they don't already have an address defined.
      "people": {
        "*": {
          // build the fullName from the first and last names
          //
          // @(1,firstName)
          //  -  is "evaluated" before being passed to the =concat function.
          //  -  means go up two levels, and then come back down and grab
          //      the value from firstName
          "fullName": "=concat(@(1,firstName),' ',@(1,lastName))",
          //
          // Suffix of "?" means only match if the input actually has an "address"
          "address?": {
            // The transform "modify-default-beta" will only match if the
            //  "left hand side" does not exist or is null
            "state": "Texas"
          }
        }
      }
    }
  }
]
```
output:-
```
{
  "x" : [ 3, 2, 1, "go" ],
  "small" : "small",
  "BIG" : "BIG",
  "people" : [ {
    "firstName" : "Bob",
    "lastName" : "Smith",
    "address" : {
      "state" : "Texas"
    },
    "fullName" : "Bob Smith"
  }, {
    "firstName" : "Sterling",
    "lastName" : "Archer",
    "fullName" : "Sterling Archer"
  } ],
  "y" : "3,2,1,go",
  "z" : "3 2 1 go",
  "small_toUpper" : "SMALL",
  "BIG_toLower" : "big"
}
```



## Escaping Special Characters :-
If our key or value in input tree contains special reserved character use '\\' before that key name.
input:-
```
{
  "@data": {
    "clientId": "1234",
    "clientName": "Acme"
  }
}
```
spec:-
```
[
  {
    "operation": "shift",
    "spec": {
      "\\@data": "newData"
    }
  }
]
```
output:-
```
{
  "newData" : {
    "clientId" : "1234",
    "clientName" : "Acme"
  }
}
```
## Map to list conversion
input 
```
{
  "ratings": {
    "primary": 5,
    "quality": 4,
    "design": 5
  }
}
```
spec
```
[
  {
    "operation": "shift",
    "spec": {
      "ratings": {
        "*": {
          // #2 means go three levels up the tree (count from 0),
          //  and ask the "ratings" node, how many of it's
          //  children have been matched.
          //
          // This allows us to put the Name and the Value into
          //  the same object in the Ratings array.
          "$": "Ratings[#2].Name",
          "@": "Ratings[#2].Value"
        }
      }
    }
  }
]
```
output
```
{
  "Ratings" : [ {
    "Name" : "primary",
    "Value" : 5
  }, {
    "Name" : "quality",
    "Value" : 4
  }, {
    "Name" : "design",
    "Value" : 5
  } ]
}
```
## List to Map conversion
input
```
{
  "Photos": [
    {
      "Id": "327703",
      "Caption": "TEST>> photo 1",
      "Url": "http://bob.com/0001/327703/photo.jpg"
    },
    {
      "Id": "327704",
      "Caption": "TEST>> photo 2",
      "Url": "http://bob.com/0001/327704/photo.jpg"
    }
  ]
}
```
spec
```
[
  // Flatten an array of photo objects into a prefixed
  //  soup of properties.
  {
    "operation": "shift",
    "spec": {
      "Photos": {
        "*": {
          "Id": "photo-&1-id",
          "Caption": "photo-&1-caption",
          "Url": "photo-&1-url"
        }
      }
    }
  }
]
```
output
```
{
  "photo-0-id" : "327703",
  "photo-0-caption" : "TEST>> photo 1",
  "photo-0-url" : "http://bob.com/0001/327703/photo.jpg",
  "photo-1-id" : "327704",
  "photo-1-caption" : "TEST>> photo 2",
  "photo-1-url" : "http://bob.com/0001/327704/photo.jpg"
}
```