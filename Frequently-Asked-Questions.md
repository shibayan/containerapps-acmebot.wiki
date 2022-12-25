## Automatic renew an existing certificate

All existing ACME certificates are automatically renewed 30 days before their expiration. The default check timing is 00:00 UTC.

If you need to change the time zone, use [WEBSITE_TIME_ZONE](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=csharp#ncrontab-time-zones) to set the time zone.

## How much does Azure cost?

The cost per month of Azure resources required to use Acmebot is approximately as follows. In addition, there is a separate fee for Key Vault certificates.

- Azure Functions = **<$0.01**
- Storage Account = **$0.1~$0.2**
- Application Insights = **$0.01~$0.02**

If you have a very large number of certificates to manage, or if you use the management screen frequently, the amount charged will vary.