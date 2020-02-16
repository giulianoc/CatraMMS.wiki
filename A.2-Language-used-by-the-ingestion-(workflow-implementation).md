```javascript
__WORKFLOW__:
    {
        // optional                                                                                                                                                                                                                    
        "Label": "name of the Process/ingestion",                                                                                             

        // optional                                                                                                                                                                                                                    
        "Description": "description of the Process/ingestion",                                                                                             

        // optional, default is Workflow
        "Type": "Workflow",
   
        // any variable defined here can be used (${VarName1}) in any task                                                                                             
	"Variables": [
            {  
	        "VarName1": "value 1",
	        "Description": "description 1"
            },
            {  
	        "VarName2": "value 2",
	        "Description": "description 2"
            },
	    ...
	},

        "Task": __TASK__
    }

__TASK__:
    {                                                                                                 
        "Label": "name of the task",    
             
        // One of the types defined by CatraMMS, i.e.: Add-Content, Encode,
        // Concat-Demux, Cut, EMail-Notification, ...
        "Type": "...",

        // The parameters depend on the Type of Task
        "Parameters": {
            .....                                                                             
        },                                                                                                    
        "OnSuccess": {
            "Task": __TASK__
        },
        "OnError": {
            "Task": __TASK__
        },
        "OnComplete": {
            "Task": __TASK__
        }                                                                                                   
    }                                                                                                         

// A special 'Type' of a Task is "GroupOfTasks", in this case Task will be:
"Task": {
    "Type": "GroupOfTasks",
    "Parameters": {
        // mandatory: parallel or sequential
        "ExecutionType": "parallel",

        "Tasks": [
            __TASK__,
            __TASK__
            ...
        ],                                                                                                         
        "OnSuccess": {
            "Task": __TASK__
        },                                                                                                   
        "OnError": {
            "Task": __TASK__
        },                                                                                                   
        "OnComplete": {
            "Task": __TASK__
        }                                                                                                   
    }
}                                                                                                      
```
