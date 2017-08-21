# Workflow Samples (Documentation is a work in progress )

## Setup 

Clone https://github.com/chamilaadhi/sample-workflows.git and build **sampleworkflows** project. Add built component to <CARBON_HOME>/lib folder 

## Sample 1: Deploying a custom workflow. 
**Executor: LogExecutor**

LogExecutor is a simple executor which prints the logs on console when each of the executor’s method is executed. 

To enable it, add following to deployment.yaml file in <CARBON_HOME>/conf folder .  Following is added for Application creation workflow. 

    wso2.workflowextensions:
      # Executor for Application creation workflow
      applicationCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.LogExecutor

## Sample 2: Custom executor with additional configurations. 
**Executor: PropertyExecutor**

PropertyExecutor is a sample executor to demonstrate how to pass parameters to the executor code from the executor’s configurations in deployment.yaml 

To enable it, add following to deployment.yaml file in <CARBON_HOME>/conf folder .  Following is added for Application creation workflow. 

    wso2.workflowextensions:
      # Executor for Application creation workflow
      applicationCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.PropertyExecutor
       property:
        - name: username
          value: kermit
        - name: password
          value: kermit

**PropertyExecutor** sample reads these properties and prints it on the console. 

 Refer [[PropertyExecutor.java|https://github.com/chamilaadhi/sample-workflows/blob/master/sampleworkflows/src/main/java/org/wso2/carbon/apimgt/sampleworkflow/PropertyExecutor.java]] on how it is done. 

## Sample 3: Simple workflow approval/rejection flow. 
**Executor: SimpleApprovalExecutor**

This sample is provided to demonstrate workflow approve/reject flow in a simple manner. This sample covers basic steps that needed to be done to approve/reject a workflow task. Based on this, developer can come up with complex flows (use external BPMN engine, etc)

**Step 1: Enable workflow executor in deployment.yaml**

Following is a sample configuration to enable workflow for Application creation.

    wso2.workflowextensions:
      # Executor for Application creation workflow
      applicationCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor

**Step 2: Log in to API Store and create and application**

**SimpleApprovalExecutor** prints the workflow related information on the console and sets the workflow task to pending state (in this case put the Application to ON_HOLD) state.

Following will appear on the logs

    [2017-04-18 09:55:14,630]  INFO {org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor} - Executing Workflow Executor: SimpleApprovalExecutor#execute()
    [2017-04-18 09:55:14,631]  INFO {org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor} - ApplicationCreationWorkflow [application=org.wso2.carbon.apimgt.core.models.Application@52481144, toString()=Workflow [workflowReference=ad3597e9-a9bf-441c-89cc-f7be7aafd6a4, workflowType=AM_APPLICATION_CREATION, status=null, createdTime=2017-04-18T09:55:14.630, updatedTime=null, workflowDescription=Application creation workflow for test with tier 50PerMin by admin, externalWorkflowReference=6912f2f5-e4ee-43f3-96eb-560d5d349d0c, callbackURL=null, createdBy=admin, attributes={}]]

**execute()** Method gets executed in the **SimpleApprovalExecutor** when an application is created. 
Note down the **externalWorkflowReference** value. This reference can be used to complete the workflow process (Approve or reject) by calling the workflow rest api (this will be covered in in step 3)

    externalWorkflowReference=6912f2f5-e4ee-43f3-96eb-560d5d349d0c

**Step 3: Approve or reject workflow task by calling the workflow callback REST service**

A rest api (/workflows) is provided to complete the pending workflow tasks. Following  are the steps on how to use it to complete a pending workflow


**a. Create an Oauth application to generate Oauth2 token to access the Rest API**

All the rest APIs exposed from api manager is protected from oauth2 tokens. To access it, first create an Oauth application which can be used generate oauth2 tokens to access this API

Create an OAuth application

    curl -k -X POST -H "Authorization: Basic YWRtaW46YWRtaW4=" -H "Content-Type: application/json" -d '{"clientName":"WOFKRLOWAPP" ,"redirect_uris":"http://wso2.com/","grant_types":"password"}' "https://localhost:9443/identity/connect/register"

Sample Response: 

    {"grant_types":["password"],"client_secret_expires_at":"0","redirect_uris":["http:\/\/wso2.com\/"],"client_secret":"XbBfu0IrHC2U7s0rh8g5exgmI4Ua","client_name":"admin_767ca4b2-b211-4431-beac-4ae3998c7ff3","client_id":"JsK5Mqu6ekgN0VfX4ciYooq3pfwa"}

**b. Create Oauth2 token with scope apim:workflow_approve**

**/workflow** API is protected with scope **apim:workflow_approve** . Generate a token with that scope.

    curl -k -X POST -H "Authorization: Bearer SnNLNU1xdTZla2dOMFZmWDRjaVlvb3EzcGZ3YTpYYkJmdTBJckhDMlU3czByaDhnNWV4Z21JNFVh" -H "Content-Type: application/x-www-form-urlencoded"  -d 'grant_type=password&username=admin&password=admin&validity_period=3600&scope=apim:workflow_approve' "https://localhost:9443/oauth2/token"

Following would be a sample response. Note the scope in the response. 

    {"access_token":"d71a5820-7560-3194-8f59-e5b212fc6033","refresh_token":"105084f9-6626-35e2-8618-0e12146e5882","scope":"apim:workflow_approve","token_type":"Bearer","expires_in":3600}

**c. Invoke callback rest API to complete the workflow**

Following Admin rest API can be used to complete the workflow task
    https://localhost:9292/api/am/admin/v1.0/workflows

Following is a sample curl request to approve workflow task for application creation. **externalWorkflowReference** taken from the step 1 is used as **workflowReferenceId** parameter. Set the ‘**status**’ to **APPROVED** or **REJECTED** in the payload body

    curl -X PUT \  'https://localhost:9292/api/am/admin/v1.0/workflows/6912f2f5-e4ee-43f3-96eb-560d5d349d0c' \
      -H 'authorization: Bearer d71a5820-7560-3194-8f59-e5b212fc6033' \
      -H 'content-type: application/json' \
      -d '{"status" : "APPROVED","attributes" : {}}'

Also note the console log for following logs. It shows complete() method getting executed
 
    [2017-04-18 10:32:57,356]  INFO {org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor} - Executing Workflow Executor: SimpleApprovalExecutor#complete()

Once the task is completed, check the Application state. This should be changed to the state sent in the approval request

**Cleanup flow**

Workflow executors support additional method **cleanUpPendingTask()** to handle pending tasks if the workflow task related resource is removed before it is completed. (ex. Deleting an application before it is approved or rejected).  Developer cam implement this method to handle that scenario

To demonstrate it, log in to Store and create an application and then delete it before approving it. Following lines will be printed on the logs

     [2017-04-18 10:48:39,058]  INFO {org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor} - Executing Workflow Executor: SimpleApprovalExecutor#cleanUpPendingTask()
    [2017-04-18 10:48:39,059]  INFO {org.wso2.carbon.apimgt.sampleworkflow.SimpleApprovalExecutor} - workflowExtRef : 6912f2f5-e4ee-43f3-96eb-560d5d349d0c

**externalWorkflowReference** value passed to the execute() method is passed to **cleanUpPendingTask()** method as well.  Developer can use this reference to delete any external pending tasks . See **BPMNApprovalExecutor** sample on cleaning up pending tasks which are registered in an BPMN engine. 




## Sample 4: Workflow with BPMN engine. 
**Executor: BPMNApprovalExecutor**

This sample executor uses BPMN engine to handle the approval process. 

**Setup Activiti as BPMN server**

Activiti v5.x is used to test this.

1. Download v 5.x from https://www.activiti.org/download-links 
2. Extract the zip and get the **activiti-explorer.war** and **activiti-rest.war** from war folder and deploy them in application server (say tomcat)

3. Share database with activiti-rest and activiti-explorer applications. For that open **activiti-explorer/WEB-INF/classes/db.properties** and **activiti-rest/WEB-INF/classes/db.properties** and configure the database for both applications. for example, to share mysql db, first create a database 'activiti_db' and add following to each config files
 
    `db=mysql`

    `jdbc.driver=com.mysql.jdbc.Driver`

    `jdbc.url=jdbc:mysql://localhost:3306/activiti_db?autoReconnect=true`

    `jdbc.username=xxxx`

    `jdbc.password=xxxx`


4. Add mysql database driver to the tomcat lib folder 
5. Clone https://github.com/chamilaadhi/sample-workflows/ project and build **activiti-components** component and put it to activiti-explorer/WEB-INF/lib and activiti-rest/WEB-INF/lib folders
6. Add following dependencies to **activiti-explorer/WEB-INF/lib** and **activiti-rest/WEB-INF/lib** folders . These dependencies are used in the activiti-components project
   
    `accessors-smart-1.1.jar`

    `commons-codec-1.9.jar`

    `commons-logging-1.2.jar`

    `httpclient-4.5.3.jar`

    `httpcore-4.4.6.jar`

    `json-smart-2.2.1.jar`

    `json-path-2.2.0.jar`


7. To enable debug logs (if needed) , add log4j.logger.org.wso2.carbon.apimgt.bpmn.util.RestUtil=DEBUG to tomcat log4j.properties file in WEB-INF/classes/ location in both activiti-explorer and activiti-rest web apps
8. Start the tomcat server and go to http://localhost:8080/activiti-explorer/ and log in using kermit/kermit
9. Upload the **SampleApprovalWorkFlowProcess.bpmn** in **sample-workflows/activiti-components/src/main/resources/** location to the Activiti. For that log in to Activiti explorer go to  'Manage' page and select **Deployments -> Upload New** to upload the .bpmn file

**Configure API Manager**

1. Generate OAuth application to generate token to access the /workflow. 
 
    curl -k -X POST -H "Authorization: Basic YWRtaW46YWRtaW4=" -H "Content-Type: application/json" -d '{"clientName":"WOFKRLOWAPP" ,"redirect_uris":"http://wso2.com/","grant_types":"client_credentials"}' "https://localhost:9443/identity/connect/register"

Note: when creating the Oauth app, use a user who only can generate tokens with scope ‘apim:workflow_approve’ as a security precaution. 

2. Configure deployment.yaml 

To enable it, add following to deployment.yaml file in <CARBON_HOME>/conf folder .  Following is added for Application creation workflow. Replace the **clientId** and **clientSecret** with the values from the step 1

    wso2.workflowextensions:
      # Executor for Application creation workflow
      applicationCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.BPMNApprovalExecutor
       property:
        - name: processDefinitionKey
          value: SampleApprovalWorkFlowProcess
        - name: username
          value: kermit
        - name: password
          value: kermit
        - name: clientId
          value: IJwp9nLZ8ujYHFxUMcZbjuqNf_sa
        - name: clientSecret
          value: BBAPnfZzgpUM0cUVWsle7Fk83O8a
        - name: tokenAPI
          value: https://localhost:9443/oauth2/token
        - name: callbackUrl
          value: https://localhost:9292/api/am/admin/v1.0/workflows
        - name: serviceEndpoint
          value: http://localhost:8080/activiti-rest/service

**Test The flow**

First create and application. This will send an request to the BPMN server. Log in to **activiti-explorer** and navigate to **Tasks** section. Under the **Involved** Tab you would see the task. First assing it (select **Reassign** button and press **Select Myself** ). Once the task is assinged, A drop down menu will be visible to approve or reject the task. select one action and complete the task

**How it works**

Workflow executor does following request from the **execute()** method to the Activiti

    POST  http://localhost:8080/activiti-rest/service/runtime/process-instances
    Content-Type:application/json
    Authorization:Basic a2VybWl0Omtlcm1pdA==
    
    Payload : 
    
    {
       "processDefinitionKey":"SampleApprovalWorkFlowProcess",
       "businessKey":"5aab0371-5818-45bb-bdc9-74a102b53904",
       "variables":[
          {
             "name":"clientId",
             "value":"96463c56-e3ca-485d-ad46-d0ce0a6a3423"
          },
          {
             "name":"clientSecret",
             "value":"c4d37927-f613-42ee-8e27-a9cf4c0057e3"
          },
          {
             "name":"scope",
             "value":"apim:workflow_approve"
          },
          {
             "name":"tokenAPI",
             "value":"https://localhost:9292/keyserver/oauth2/token"
          },
          {
             "name":"callbackUrl",
             "value":"https://localhost:9292/api/am/store/v1.0/workflows"
          },
          {
             "name":"wfReference",
             "value":"5aab0371-5818-45bb-bdc9-74a102b53904"
          },
          {
             "name":"description",
             "value":"workflow description goes here"
          }
       ]
    }


Note: 
* ‘businessKey’ is the set to the external workflow referencId. By setting the businessKey, user can query any existing process instances. This can be used to delete pending tasks. 
* clientId, clientSecret are the credentials generated when creating the oauth application. 
* Use a valid user credentials in Authorization header to validate the user from Activiti



## Sample 5: Workflow with HTTP Redirections. 
**Executor: HTTPRedirectExecutor**

This sample executor demonstrates on how to add an executor to redirect the user to an external page. A sample usecase would be redirect the user to external payment portal when he subscribe to an API.
 
To enable the sample, add following to deployment.yaml file in <CARBON_HOME>/conf folder . Following is added for Application creation workflow. 

    wso2.workflowextensions:
      # Executor for Application creation workflow
      applicationCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.HTTPRedirectExecutor
       property:
        - name: redirectUrl
          value: http://wso2.com/api-management/

When an application is create from the Store, A pop-up menu is displayed and redirects user to the external page

HTTPRedirectExecutor demonstrates the use of HttpWorkflowResponse to do redirections for workflow execute tasks. See [[HTTPRedirectExecutor.java|https://github.com/chamilaadhi/sample-workflows/blob/master/sampleworkflows/src/main/java/org/wso2/carbon/apimgt/sampleworkflow/HTTPRedirectExecutor.java]]


User can pass a custom message to be displayed on the UI and can pass any additional parameters to append to the url

Try creating application from API store UI to validate this sample

## Sample 6: Workflow with billing engine. 

Executor: BillingExecutor

In this executor, when user subscribes to an api, first it checks whether the user is a registered user by querying a database and if the user does not exist, redirects that user to register in a billing engine. If the user is in the database, allow to subscribe.

Setting up API Manager

To enable it, add following to deployment.yaml file in <CARBON_HOME>/conf folder .  This executor is written for subscription workflow.  

    wso2.workflowextensions:
      # Executor for subscription creation workflow
      subscriptionCreation:
       executor: org.wso2.carbon.apimgt.sampleworkflow.BillingExecutor
       property:
        - name: billingEngineUrl
          value: http://localhost:8080/apim-billing-engine-2.0.0/app/main
        - name: apimStoreUrl
          value: https://localhost:9292/store/
        - name: callbackUrl
          value: https://localhost:9292/api/am/store/v1.0/workflows

2. Create Database for billing engine. 

Sample engine uses mysql database. Create database named ‘billing’. Tables related to this will be generated during the first login to the billing engine

3.  Add datasource pointing to the ‘billing’ database

        <datasource>
            <name>BILLING_DB</name>
            <description>The datasource used for APIM</description>
            <jndiConfig>
                <name>jdbc/BILLING_DB</name>
            </jndiConfig>
            <definition type="RDBMS">
                <configuration>
                    <url>jdbc:mysql://172.17.0.2:3306/billing?autoReconnect=true</url>
                    <username>root</username>
                    <password>123</password>
                    <driverClassName>com.mysql.jdbc.Driver</driverClassName>
                    <maxActive>50</maxActive>
                    <maxWait>60000</maxWait>
                    <testOnBorrow>true</testOnBorrow>
                    <validationQuery>SELECT 1</validationQuery>
                    <validationInterval>30000</validationInterval>
                    <defaultAutoCommit>false</defaultAutoCommit>
                </configuration>
            </definition>
        </datasource>

4.  Add mysql connector to the lib folder
5. Add the custom executor to the lib folder (copy httpclient libs)
6. Start API manager and generate an Oauth application for workflow callback rest api and get a clientId , clientSecret for that application

curl -k -X POST -H "Authorization: Basic YWRtaW46YWRtaW4=" -H "Content-Type: application/json" -d '{"clientName":"WOFKRLOWAPP"}' "https://localhost:9292/keyserver/identity/connect/register"


Setting up billing engine

Get the sample billing engine provided in the repository
Build the project and locate the war file.
Deploy the war in the Tomcat container.
Locate the deploy webapp and edit the <apim-billing-engine-home>/WEB-INF/classes/datasource.properties file as shown below. Set the clientId and clientSecret values with the values retrieved for the Oauth Application

url=jdbc:mysql://172.17.0.2:3306/billing
username=root
password=123
driverClassName=com.mysql.jdbc.Driver
dialect=org.hibernate.dialect.MySQL5InnoDBDialect 
apimStoreUrl=https://localhost:9443/
apimUserName=admin
apimPassword=admin
clientId=6277654a-1ce1-4888-9042-c7e6ad079309
clientSecret=667574a4-95be-412a-b1de-372de251c915
tokenAPI=https://localhost:9292/keyserver/oauth2/token
tokenScope=apim:workflow_approve
dasUrl=https://localhost:9444/
dasUserName=admin
dasPassword=admin
jksPath=/home/chamila/WSO2/Feature/Workflow-c5/apache-tomcat-8.0.33/webapps/apim-billing-engine-2.0.0/WEB-INF/classes/wso2-jks/wso2carbon.jks
jksPassword=wso2carbon

Define the billing plan
There are two different billing plans in the system to reflect the WSO2 API Manager billing model:
One is the standard usage plan, which charges based on the subscription fee and fee per additional request.

Figure 2: Define standard billing plan
The other is the usage plan, which charges per request.

Figure 3: Define usage billing plan

