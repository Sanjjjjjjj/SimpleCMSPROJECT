1) COST ANALYSIS:
       Virtual machines requires us to pay for the entire compute instance,storage and other resources irrespective of usage while App Service uses a pay-as-you-go model based on usage.
       So, according to cost analysis app service is a good choice for this project
2) Scalability:
      Virtual Machines are either manual or semi-automatic while App Service offers automatic scaling
3) Availability:
       Virtual Machine availability depends on infrastructure and involves additional setup and costs while App Service provides high availability.
4) WorkFlow:
        WorkFlow involves everysetup in Virtual Machine while AppService  handles deployment automatically via github or any other platforms.

App Service is more cost-effective,easier to manage for a light-weight web application.It supprots automatic updates and built-in HTTPS, which reduces overload . 
Our Project CMS App runs a flask backend with Azure SQL database and blob storage , so choosing App Service is best.