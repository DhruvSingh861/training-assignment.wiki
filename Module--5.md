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