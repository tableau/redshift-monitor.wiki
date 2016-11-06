In order to run redshift-monitor, you must create a repository to store Redshift metrics in, then edit, upload and configure an AWS Lambda function.

## Setup Database

Create a PostgreSQL RDS instance in Redshift. Choose whatever instance size you’d like: it won’t be very active in terms of WRITE activity, and you’ll likely create a Tableau Data Extract against this dataset from Tableau Desktop anyway…so you can probably go “small”

![](https://cloud.githubusercontent.com/assets/4821360/19211707/592eec5a-8d75-11e6-970c-1067eca90bfb.png)

Connect to the database with psql or tool like pgadmin3 / pgadmin4. Create a new database named **redshift-data**:

![](https://cloud.githubusercontent.com/assets/4821360/19211759/d340e39e-8d76-11e6-9af6-527cbea4b25c.png) ![](https://cloud.githubusercontent.com/assets/4821360/19211706/592e561e-8d75-11e6-9c03-6550182b311e.png)

Connect to the **redshift-database**, and execute the **create-table.sql** script:

![](https://cloud.githubusercontent.com/assets/4821360/19211735/63ff7996-8d76-11e6-953c-49072cfb4eb9.png)

Note that this script assigns ownership of the **sequence** and **table** to a user who will not exist in your Postgres instance. Before running the script, _plug in a different user_ for the GRANTs.

## Modify connection properties for your databases

Open **redshift-monitor.zip** and extract redshiftmonitor.js to your desktop. 

![](https://cloud.githubusercontent.com/assets/4821360/19211792/99b690e6-8d77-11e6-8a24-2b663f571b87.png)

Open **redshiftmonitor.js** with a text and/or code editor and modify the following properties for both the Redshift and PostgreSQL connections: 

* **user**: A valid username with permissions to connect to the server and database
* **database**: The database to connect to. For Redshift, this will be the database which contains tables you wish to check for skew / distribution values. You must include a database name for this value, even if you don’t care about looking at database-specific characteristics. Keep the database property ‘redshift-data’ for pgConfig.
* **password**: The password for “user”.  Yeah, in plain text. Sorry. We’ll use AWS’s KMS to encrypt this value in a future build. But not yet.
* **port**: The port your instance listens on
* **host**: DNS hostname of your instance

When you are through, update the zip file with your modified *.js

![](https://cloud.githubusercontent.com/assets/4821360/19211790/99b28f28-8d77-11e6-92e4-e7e9de9f460c.png)

Optionally, update either the  **showDebug** or **hourToCollectLAstSevenDaysMetrics** properties:

![](https://cloud.githubusercontent.com/assets/4821360/19211791/99b2e220-8d77-11e6-9346-f4e3faed607c.png)

### showDebug
By default, redshift-monitor delivers basic information in the CloudWatch logs: 

![](https://cloud.githubusercontent.com/assets/4821360/19211832/a5119480-8d78-11e6-9761-07ca976f5884.png)

Setting showDebug to true will toggle to a very verbose log which can be useful for troubleshooting purposes. 

### hourToCollectLastSevenDaysMetrics

Some of the queries in “our collection” don’t need and/or shouldn’t be fired every hour. Use **hourstoCollectLastSevenDaysMetrics** to set the hour (in GMT) which they will. Keep in mind that Lambda uses GMT vs. whatever time zone you happen to live in. If this function is executed _at the console_ in Singapore (GMT + 8) with a hourstoCollectLastSevenDaysMetrics value of 12, the “7 day” queries will fire once during the hour of 12p (4a GMT). In Lambda, the queries will fire during the hour of 4a, local Singapore time. 

**Don't forget** to replace the redshiftmonitor.js in the zip file with the one you just modified! Later, you'll be uploading this *.zip to AWS.

## Create a Lambda Function and Cloud Watch Trigger to Execute it

### First, create an IAM role which will allow your function to execute:
* Login to the AWS console and  go to **IAM service**.
* In the left-hand navigation list, click **Roles**. 
* Click C**reate New Role**.
* Create a role with a Role Name of **myLambdaRedshiftRole**. Click **Next Step**.
* Click the **Select** button for **AWS Lambda** in the AWS Services Roles list.
* Scroll and/or Filter down to the **AWSLambdaVPCAccessExecutionRole**. Select it. 
* Click **Next Step**, and then **Create Role**. 

### Create the function

* Login to the AWS console. Select the Lambda Service.
* If you’ve never created a Lambda function before, you’ll be presented with a welcome screen. Click **Get Started Now**.
* Click **Create a Lambda Function**.
* Underneath the list of “blueprints”, click **Skip**.
* On the Configure Triggers page, click inside the “dotted square”, then select **CloudWatch Events – Schedule**.
* You’ll be presented with an empty rule. Fill the following properties in as follows:

![](https://cloud.githubusercontent.com/assets/4821360/19216873/8ed006a6-8e00-11e6-9626-820a227f3fcc.png)

**Rule name**: Hourly

**Rule Description**: Something appropriate, like “Execute Every Hour”

**Schedule Expression**: rate (1 hour)

**Enable Trigger**: checked


![](https://cloud.githubusercontent.com/assets/4821360/19216877/acf9ba32-8e00-11e6-876b-cf7b5137da2f.png)

* Click **Next**. 
* In the **Configure Function** screen, fill in the following properties: 

**Name**: myRedshiftFunction (or some other pithy descriptor)

**Description (Optional)**: Knock yourself out. Describe something

**Runtime**: Node.js 4.3

**Code entry type**: Upload a Zip file


![](https://cloud.githubusercontent.com/assets/4821360/19216889/4c61ab3e-8e01-11e6-9ec2-8f4178d4995d.png)

* Click the **Upload** button associated with Function Package and select the **redshiftmonitor.zip** file you recently modified. 
* Enter (exactly) **redshiftmonitor.myHandler** in the **Handler** text box. 
* In the **Role** property, select **Choose an existing role**.
* Under **Existing role**, choose the role you just created (**myLamdaRedshiftRole**). 

![](https://cloud.githubusercontent.com/assets/4821360/19216888/4c3722c4-8e01-11e6-8de4-2586e7f3cd01.png)

* Under **Advanced Settings**, change the **Timeout** value. There is no “right” value as the correct one depends on how quickly your Redshift cluster can answer the questions the Lambda function will ask. At **1 min, 30 sec** (a very long timeout period for Lambda), I still saw a timeout every few days while driving 95%+ CPU load on my test cluster. You will need to experiment. If your function times out, you will "lose" data for the period in question as we do not retry.  If you know how to leverage WLM user & query groups, consider using a Redshift login which causes the queries to be executed on the super-user queue, so less waiting would be required. 

* Click **Next**, and then **Create Function**. 
* If you wish, click the **Test** button. The function currently takes no input parameters, so a template like this will work fine: 

![](https://cloud.githubusercontent.com/assets/4821360/19216942/c7a4eba6-8e03-11e6-8884-4153b8a996ae.png)

* Click **Save and Test**. You will likely see something like the following after a few moments:

![](https://cloud.githubusercontent.com/assets/4821360/19216941/c77a0260-8e03-11e6-8fe3-a4606b770e69.png)

**Note:** For reasons unknown, it’s not _completely_ unusual for there to be a connection error against PostgreSQL the first time you test. Wait a minute or so, then just try testing again. Should work unless you're dealing with a "real" problem.

## Where is the sample Tableau workbook? 

[It's here.](https://github.com/tableau/redshift-monitor/wiki)

## Where are my logs?

Over here: 

* Login to the AWS console. Select the** Lambda Service**.
* In the **Function List**, click on the name of your Function.
* Click the **Monitoring** tab.
* On the right, click **View logs in CloudWatch**. 
* You will see a history of log streams, one for each Lambda Function execution. Open one: 

![](https://cloud.githubusercontent.com/assets/4821360/19216968/a42bca9a-8e04-11e6-84b1-fa17b4f09b73.png)

* Choosing the Text radio button will allow you to semi-easily copy/paste text…

## Other Stuff: 

Note that the Lambda-ready function is in a file called redshiftmonitor.js. A second file named redshift-monitor.js (note the “-“) and associated package.json file can be used on your desktop if you like to play with Node. Do a standard NPM install to pull down the packages necessary for the code to run on your desktop. 

