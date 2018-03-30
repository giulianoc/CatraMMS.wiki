```javascript
WORKFLOW:
    {                                                                                                                                                                                                                          
        "Label": "name of the Process/ingestion",                                                                                             
        "Type": "Process",                                                                                         
                 
        // any variable defined here can be used ($[VarName1]) in any task                                                                                             
	Vars: {  
		VarName1: "valore 1",
		VarName2: "valore 2",
		...
	},

        TASK
    }

TASK:
    "Task": {                                                                                                 
        "Label": "name of the task",                                            
        "Type": "One of the types defined by CatraMMS",                                                                       
        "DetailsParameters": {
            .....                                                                             
        },                                                                                                    
        "OnSuccessTask": // this is a TASK labelled as "OnSuccessTask" instead of "Task"                                                                                                   
        "OnErrorTask": // this is a TASK labelled as "OnErrorTask" instead of "Task"                                                                                   
        "OnCompleteTask": // this is a TASK labelled as "OnCompleteTask" instead of "Task"                                                                                    
    }                                                                                                         
```