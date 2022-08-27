Welcome to the Azure-Repos-Project1 wiki!
Project Name:-  Trend Analysis with Covid-19 data.
Objective:- Analysis Covid-19 cases and find some insights out of it. Predict the Trend of spread in future.
Requirement: -
•	Ingest data from sources such as HTTP and Azure Blob Storage into Azure Data Lake Gen2 using Azure Data Factory (ADF)
•	transform data using Data Flows in Azure Data Factory (ADF) and load into Azure Data Lake Storage Gen2
•	transform data using Databricks Notebook Activity in Azure Data Factory (ADF) and load into Azure Data Lake Storage Gen2
•	transform data using Azure HDInsight Activity in Azure Data Factory (ADF) and load into Azure Data Lake Storage Gen2
•	load transformed data from Azure Data Lake Storage Gen2 to Azure SQL Database using Azure Data Factory (ADF)
•	Creation of pipeline, Trigger the pipeline and schedule the pipeline by using Azure Data Factory (ADF).
•	Monitor the Pipeline using Azure Data Factory (ADF), Azure Monitor and Log Analytics.
•	Data Analytics with Databricks and HDinsight.
•	Visualization of data with Power BI tool
•	Based on the Transformed data in Datalake Machine Learning ML modules will be generated to predict the Trends.
Components or Cloud Services:- 
•	Storage -Azure BLOB Storage, Azure Data Lake.
•	Relational database - Azure SQL Server 
•	Data Warehouse - Azure Data Factory
•	Data Transform - Azure Databricks or Azure HDInsight
•	Analytical tool - Azure Databricks or Azure HDInsight
•	Visualization Tool - Microsoft Power BI
•	Data Prediction - Azure AutoML Service
•	Authentication and Authorization - Azure Active Directory
•	Access Control - Roll Based Access Control(RBAC)
•	Security - Azure Key Vault service, Access Control List (ACL), Firewall service.
•	Monitoring - Azure Motoring and Log Analytics service.
Approach of Implementation:-
Azure Data Factory
•	Building a solution architecture for a data engineering solution using Azure Data Engineering technologies such as Azure Data Factory (ADF), Azure Data Lake Gen2, Azure Blob Storage, Azure SQL Database, Azure Databricks, Azure HDInsight and Microsoft PowerBI.
•	Integrating data from HTTP clients, Azure Blob Storage and Azure Data Lake Gen2 using Azure Data Factory.
•	Branching and Chaining activities in Azure Data Factory (ADF) Pipelines using control flow activities such as Get Metadata. If Condition, ForEach, Delete, Validation etc.
•	Using Parameters and Variables in Pipelines, Datasets and LinkedServices to create a metadata driven pipelines in Azure Data Factory (ADF)
•	Debugging the data pipelines and resolving issues.
•	Scheduling pipelines using triggers such as Event Trigger, Schedule Trigger and Tumbling Window Trigger in Azure Data Factory (ADF)
•	Creating Mapping Data Flows to create transformation logic. The course covers all of the transformation steps such as Source, Filter, Select, Pivot, Lookup, Conditional Split, Derived Column, Aggregate, Join and Sink transformation.
•	Debugging data flows, investigating issues, fixing failures etc
•	Implementing Azure Data Factory pipelines to invoke Mapping Data Flows and executing them.
•	Creating ADF pipelines to execute HDInsight activities and carry out data transformations.
•	Creating ADF pipelines to execute Databricks Notebook activities to carry out transformations.
•	Creating dependency between pipelines to orchestrate the data flow
•	Creating dependency between triggers to orchestrate the data flow
•	Monitoring data pipelines, creating alerts, reporting of metrics from the Azure Data Factory Monitor.
•	Monitoring of Data Factory pipelines using Azure Monitor and setting diagnostic setting to be forwarded to Azure Storage Account or Log Analytics Workspace.
•	Creating Log Analytics workspace, creating workbooks and charts from log analytics on the Azure Data Factory pipelines
•	Implementing the Azure Data Factory Analytics monitoring tool and how to extend the capability further.
Azure Storage Solutions
•	Creating Azure Storage Account, Creating containers, Uploading data, Access Control (IAM), Using Azure Storage explorer to interact with the storage account
•	Creating Azure Data Lake Gen2, Creating containers, Uploading data, Access Control (IAM), Using Azure Storage explorer to interact with the storage account
•	Creating Azure SQL Database, Pricing Tiers, Creating Admin User, Creating Tables, Loading Data and Querying the database.
Azure HDInsight & Databricks
•	Creating HDInsight Clusters, Interacting with the UI, Using Ambari, Creating Hive tables, Invoking HDInsight activities from Azure Data Factory
•	Creating Azure Databricks Workspace, Creating Databricks clusters, Mounting storage accounts, Creating Databricks notebooks, performing transformations using Databricks notebooks, Invoking Databricks notebooks from Azure Data Factory.
Azure Auto machine Learning and Visualization
•	Accelerate model creation with the automated machine learning no-code UI or SDK, or take advantage of interoperability with Microsoft Power BI, Dynamics 365, and data labeling. Build highly accurate models with automated machine learning, which makes the best selection from among a wide array of algorithms and hyperparameters. Customize your models quickly and have more control over experiment completion criteria, thresholds, validations, and blocked algorithms. Discover common errors and inconsistencies in your data through guardrails and correct them automatically.
Azure Security and Monitoring


 
Implementation Steps:-CI  ELT OMS PC BA
1.	Configuration (C) - Setup the Environment.
	Creating Azure Account
Free Account - https://azure.microsoft.com/en-gb/free/
	Azure Portal Overview
Azure Portal - https://azure.microsoft.com/en-gb/free/students/

	Creating Azure Storage Account
https://docs.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal
                  <Details step with Screen Shot>
	Create Azure Data Lake Gen2
https://docs.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account
                  <Details step with Screen Shot>
	Creating Azure SQL Database
https://docs.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?tabs=azure-portal
               <Details step with Screen Shot>

	Creating Azure Data Factory
https://docs.microsoft.com/en-gb/azure/data-factory/quickstart-create-data-factory-portal
                  <Details step with Screen Shot>


   
2.	Identity and Security(I) - Implementation of Identity and Access management with Active Directory and Roll Based Access Control(RBAC)
   

3.	Ingestion (E)- Data ingestion from web site(ECDC Covid-19 data)
  https://www.ecdc.europa.eu/en/covid-19/data
   

4.	Load (L)- Data Load into Data Lake
5.	Transform (T) - Data Flow, Data Preparation, Data Transform with HDinsight and Databricks

6.	Orchestration(O)- Orchestrate Data Flow, Data Preparation, Data Transform part under a Azure Data Factory Pipeline. Schedule the pipeline.
7.	Monitoring (M)- Monitor the Pipeline(W)
8.	Security (S) - Implementation of data security with ACL, Key Vault, data encryption, data Masking.

9.	Process Analysis(P)- Data Analysis with HDinsight and Databricks
10.	Copy(C) - Copy analyzed summarized data into Data Lake and Azure SQL Server database. 

11.	BI Report(B) -Publish and Represent the Data insights with PowerBI reports
12.	AutoML Prediction(A)- Prediction trend with Machine Learning models.

Solution Architecture
 

Deployment
Manual by Export ARM template from source system and import it in destination system.
	Azure Data Factory | export and import using ARM templates | deployment | Dev to Prod Environment
o	https://www.youtube.com/watch?v=JUjDlSfs_nY
	Export Resource from Azure portal and import with Powershell
o	https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/template-tutorial-export-template?tabs=azure-powershell 


Deployment for Next environment.
   Azure Resource Manager documentation | Microsoft Docs
Deploy resources with PowerShell and template - Azure Resource Manager | Microsoft Docs
Configuration (C) - Setup the Environment.
	Creating Azure Account
Free Account - https://azure.microsoft.com/en-gb/free/
	Azure Portal Overview
Azure Portal - https://azure.microsoft.com/en-gb/free/students/

	Creating Azure Storage Account
https://docs.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal
                  <Deployment steps with Scripts>
	Create Azure Data Lake Gen2
https://docs.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account
                  <Deployment steps with Scripts>

	Creating Azure SQL Database
https://docs.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?tabs=azure-portal
               <Deployment steps with Scripts>

	Creating Azure Data Factory
https://docs.microsoft.com/en-gb/azure/data-factory/quickstart-create-data-factory-portal
                  <Deployment steps with Scripts>


   
13.	Identity and Security(I) - Implementation of Identity and Access management with Active Directory and Roll Based Access Control(RBAC)
   

14.	Ingestion (E)- Data ingestion from web site(ECDC Covid-19 data)
15.	Load (L)- Data Load into Data Lake
16.	Transform (T) - Data Flow, Data Preparation, Data Transform with HDinsight and Databricks

17.	Orchestration(O)- Orchestrate Data Flow, Data Preparation, Data Transform part under a Azure Data Factory Pipeline. Schedule the pipeline.
18.	Monitoring (M)- Monitor the Pipeline(W)
19.	Security (S) - Implementation of data security with ACL, Key Vault, data encryption, data Masking.

20.	Process Analysis(P)- Data Analysis with HDinsight and Databricks
21.	Copy(C) - Copy analyzed summarized data into Data Lake and Azure SQL Server database. 

22.	BI Report(B) -Publish and Represent the Data insights with PowerBI reports
23.	AutoML Prediction(A)- Prediction trend with Machine Learning models.



Limitation- Performance is in Satisfactory level with Large amount of data.
Future Scope-
          Replace the ELT setup with Modern Data Ware house like Azure Synapse.
         Stream Analytics can be introduced to get more real time data.
         Replacement of Manual Deployment with Azure Devops CI/CD Pipeline.

Conclusion-
               This is a base level product there is scope of improvement with enterprise level infrastructure.

References:-
   https://docs.microsoft.com/en-us/azure/?product=popular

