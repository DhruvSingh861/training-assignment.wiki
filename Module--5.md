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
Shift operation is used to shift the position of fields within the JSON data. It takes a specification of how the input should be shifted and returns the shifted output. The specification is defined in the form of a JSON object, where keys represent the fields to be shifted and values represent the new location of those fields. The Shift operation is mainly used to reorder or restructure the JSON data.

### Default:
Default operation is used to provide default values for missing fields in the JSON data. It takes a specification of default values and returns the updated output with default values added. The specification is defined in the form of a JSON object, where keys represent the fields that need default values and values represent the default value to be added.

### Remove:
Remove operation is used to remove fields from the JSON data. It takes a specification of fields to be removed and returns the updated output with those fields removed. The specification is defined in the form of a JSON array, where each element represents the field to be removed.

### Sort:
Sort operation is used to sort the fields of JSON data. It takes a specification of how the fields should be sorted and returns the updated output with sorted fields. The specification is defined in the form of a JSON object, where keys represent the fields to be sorted and values represent the order in which they should be sorted.

### Cardinality:
Cardinality operation is used to extract the number of elements in a JSON array or the number of fields in a JSON object. It takes no specification and returns a numeric value indicating the number of elements/fields.

### Modify-default-beta:
Modify-default-beta operation is used to modify the values of the fields in the JSON data. It takes a specification of how the values should be modified and returns the updated output. The specification is defined in the form of a JSON object, where keys represent the fields to be modified and values represent the modification to be applied.

### Modify-overwrite-beta:
Modify-overwrite-beta operation is used to overwrite the values of the fields in the JSON data. It takes a specification of new values and returns the updated output with the new values overwritten. The specification is defined in the form of a JSON object, where keys represent the fields to be overwritten and values represent the new value to be applied.