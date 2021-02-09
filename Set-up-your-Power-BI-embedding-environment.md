Use this quick, 5-step process, to set up a **dev environment** and start embedding analytics in your application.

Then, when you’re ready to build a production-ready solution, we recommend setting up service principal [Learn how to use service principal](https://go.microsoft.com/fwlink/?linkid=2093139)
Need help? Check out Microsoft's [troubleshooting guide](https://go.microsoft.com/fwlink/?linkid=874580)

# Master accounts and service principals
You can setup the module using a Master account or a service principal. A master account is a Power BI Pro licensed user, that can be normally used on dev/test environments. For production environments, Microsoft recommends to setup a service principal so no Power BI Pro license is needed to connect DNN with a Power BI Embedded workspace. In any case, the master account or the service principal needs permissions to access the workspace before it can be registered on DNN. 

Master accounts come with a limited number of "embed tokens" that should be sufficient to setup the environment even without using a Power BI Embedded capacity, that is using a regular workspace instead one with the "Premium" icon on it. If you run out of embed tokens on the master account, the result is that you can't embed more reports on the website until you change the workspace to use a Power BI Embedded capacity. 

You can check the % of the usage of tokens so you can have an idea on where you stand using [Get Available Features API](https://docs.microsoft.com/en-us/rest/api/power-bi/availablefeatures/getavailablefeatures) call.


