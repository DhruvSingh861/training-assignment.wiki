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
"operations": defines the type of transformation that will be applied  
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
### *
### @
### $
### #
### |