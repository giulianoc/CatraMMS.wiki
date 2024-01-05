GroupOfTasks is a special Type used when the Workflow has to execute a list of Tasks.
The Group-Of-Tasks receives the output of all the executed Tasks.
The output received by the Group-Of-Tasks follows the order specified into the Workflow.

The Tasks could be executed in Parallel or Sequentially setting the 'ExecutionType' parameter.

   * Group Of Tasks [**JSON format**](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_00_GroupOfTasks_JSON_Format.txt) (body of the POST)

* Here follows some examples (body of the POST)
   * simple ([JSON example](https://github.com/giulianoc/CatraMMS/blob/master/docs/TASK_00_Example_1.txt))
