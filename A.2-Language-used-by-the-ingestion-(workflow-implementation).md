```javascript
WORKFLOW:
    {                                                                                                                                                                                                                          
        "Label": "1",                                                                                             
        "Type": "Process",                                                                                         
                                                                                                              
	Vars: {
		VarName1: "valore 1",
		VarName2: "valore 2",
		...
	},

        TASK
    }

TASK:
    "Task": {                                                                                                 
        "Label": "nome univoco del task all'interno del processo",                                            
        "Type": "One of the types defined by CatraMMS",                                                                       
        "DetailsParameters": {
            .....                                                                             
        },                                                                                                    
        "OnSuccessTask": // this is a TASK labelled as "OnSuccessTask" instead of "Task"                                                                                                   
        "OnErrorTask": // this is a TASK labelled as "OnErrorTask" instead of "Task"                                                                                   
        "OnCompleteTask": // this is a TASK labelled as "OnCompleteTask" instead of "Task"                                                                                    
    }                                                                                                         
```