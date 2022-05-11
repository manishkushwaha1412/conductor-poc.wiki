Welcome to the conductor-poc wiki!

I have created a small POC in netflix conductor. In this POC I have created couple of microservices which will be called by a workflow. Workflow contains multiple tasks and each task will be associated with one microservice. If all microservices are executed successfully then workflow will be success and completed else it will be failed. 

Actual POC 
![general-workflow](https://user-images.githubusercontent.com/62668735/167772960-46afb5fd-1e5a-47f5-aaa3-77ca5deeb361.png)

Flow will check if customer is available for given Id or not if available then get the address of customer else create customer. 

1. If customer present then get the address 
![customer_id_found](https://user-images.githubusercontent.com/62668735/167773048-49e018cc-1a38-4a68-9ce7-4ec237b5158b.png)

2. If address microservice is down then task will retry the same which is configured in the task
![address_service_down_retrial](https://user-images.githubusercontent.com/62668735/167773120-ab806bc4-62f7-40c2-96ed-8b79d0e7e4d6.png)

3. If address not found then go ahead and create customer 
![create_customer_flow](https://user-images.githubusercontent.com/62668735/167773164-3b785e6a-29c0-4c38-96ed-42946f1bffe7.png)

4. Another scenario where create customer service is down 
![workflow_failed_create_customer](https://user-images.githubusercontent.com/62668735/167773213-0d5e1ece-9b73-431a-85ec-b518e6fbe986.png)

5. If customer service is down then task will retry scenario which is configured if all times it failed then complete workflow will be failed. In this case we need to retriever workflow where it is failed (success tasks will be ignored in this case)
![workflow_retrial_success](https://user-images.githubusercontent.com/62668735/167773388-2ee31e7b-259c-41ce-8f90-c2a1ce9b6640.png)

**Scenario which has been executed in the POC **
 - Tasks Retrial 
 Each task will have a retrial count and in POC i have kept retrial as 3 so if task is not successfully executed even after retrial then complete workflow will be failed (let's say if task A is calling Microservice A which is down then it will retry for 3 times in a dedicated interval which we can configure, if task A could not executed successfully even after retrial then complete workflow will marked as failed [this also we can configure]). 
  - Workflow retrial 
If workflow is failed then we will have an option in Netflix conductor UI to RETRIGGER WORKFLOW where task has been failed. Assume if we have 5 tasks in a workflow and 3 tasks have been executed successfully and the 4th one is failed after retrial then the complete workflow will fail. We can retrigger workflow again from task 4 from conductor ui even though service/API call. 

**Advantage**
* JSON is being used as an input so it's easy for us to write tasks and workflow and based on business required/needs we can change workflow at any time. 
* Conductor can deploy as a microservice in any web server or even docker container as well. 
* Conductor UI can show configured tasks and workflows and if in case any issues then workflow can be triggered from UI as well.
Workflow can be paused/resumed/terminated though UI itself.
* compatible with gradle and maven both.

**Disadvantage**
* Business user can not write workflow as its uses JSON and for small workflow we have to write huge JSONs 

**Known Issues in conductor **
* The Conductor UI dashboard is not working and the same has been reported to Netflix. 
* A Couple of APIs are not working like conductor dashboard search APIs.

**TODO**
* It uses in memory data which we need to change to our dedicated database 
* As of now its open now restriction as security is not there, we need to add the same to restrict. Only valid users should be able to execute API/ operate though UI.
* Should work on the logging part as well in order to get each payload on the log. 

**Prerequisites **
* We should identify tasks and each task will be associated with microservices 
* Once tasks are done we should create a workflow which will be executed in the conductor. There are many conditions like WHILE/CONDITION/SWITCH/DO-WHILE/FORK/JOIN etc. which can be used on different business cases. 
* It uses java 11 or higher version

Install Workflow conductor in your local visit official page below 
https://netflix.github.io/conductor/server/

Or you can install from below github repository as well 
https://repo1.maven.org/maven2/com/netflix/conductor/conductor-server/3.7.2/conductor-server-3.7.2-boot.jar

once this jar is downloaded to your local just run this as service 
java -jar conductor-server-3.7.2-boot.jar

and then run below command to run UI 
yarn clean 
yarn run start 

if yarn is not installed then you need to follow below link for the same 

Prerequisites
1. JDK 11 or greater
1. Node for building and running UI. Install from https://nodejs.org/en/download/package-manager/
1. Yarn for building and running UI. https://classic.yarnpkg.com/en/docs/install.
