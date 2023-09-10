```javascript
__WORKFLOW__:
    {
        // any variable defined here can be used (${VarName1}) in any task                                                                                             
	"variables":
        [
            {  
	        "varName1": "value 1",
	        "description": "description 1"
            },
            {  
	        "varName2": "value 2",
	        "description": "description 2"
            },
	    ...
	],

        // optional                                                                                                                                                                                                                    
        "label": "name of the Process/ingestion",                                                                                             

        // optional                                                                                                                                                                                                                    
        "description": "description of the Process/ingestion",                                                                                             

        // optional, default is Workflow
        "type": "Workflow",
   
        "task": __TASK__
    }

__TASK__:
    {                                                                                                 
        "label": "name of the task",    
             
        // One of the types defined by CatraMMS, i.e.: Add-Content, Encode,
        // Concat-Demux, Cut, EMail-Notification, ...
        "type": "...",

        // The parameters depend on the Type of Task
        "parameters": 
        {
            .....                                                                             
        },                                                                                                    
        "onSuccess": 
        {
            "task": __TASK__
        },
        "onError": 
        {
            "task": __TASK__
        },
        "onComplete": 
        {
            "task": __TASK__
        }                                                                                                   
    }                                                                                                         

// A special 'Type' of a Task is "GroupOfTasks", in this case Task will be:
"task": 
{
    "type": "GroupOfTasks",
    "parameters": 
    {
        // mandatory: parallel or sequential
        "executionType": "parallel",

        "tasks": 
        [
            __TASK__,
            __TASK__
            ...
        ],                                                                                                         
        "onSuccess": 
        {
            "task": __TASK__
        },                                                                                                   
        "onError": 
        {
            "task": __TASK__
        },                                                                                                   
        "onComplete": 
        {
            "task": __TASK__
        }                                                                                                   
    }
}                                                                                                      
```
