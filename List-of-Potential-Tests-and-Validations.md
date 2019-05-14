Input Validation
* Variable assertions for types indicated in input form (ensure vales of the correct type)
* Variable inspection for ranges and thresh holds.
* Variable structure enforcement --> ensure structure is as expected
Specific Input Constrain Notes (combinations of inputs that should flag errors)
* ExpWorkflowVer = 3 should only be used with LBL
* ExpWorkflowVer = 3 should not have wellcount > 24
* ExpWorkflowVer requires exp*_split defined

Module Tests

System Tests
* Stateset can be generated for experiment 1 using any combination of reagents.  This would be test that requires a long time to run, but values should remain the same if the inputs are the same. The ground truth can be generated once and then tested against future versions of the code.
