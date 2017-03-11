##### Orchestration using Heat Template

* Ensure that heat module is available on devstack controller node. 
* Create a YAML file defining the service details that you want to run on devstack cloud infrastructure.
* Log in to devstack Horizon dashboard and navigate to Project-> Orchestration-> Stacks.
* Click on "Launch Stack" option and select the YAML file. Alternatively, you can directly paste the YAML file content to the test area provided in the screen.
* Click "Next". A parameter page pops up where you can customize the service parameters.
* Click "Launch" option to deploy your service stack.
* Upon successful status of "stack creation complete", you can log in to the instance and access.

#### Thank You !