# CloudFlare Purge Cache Module for DNN  
This open-source module allows you to authorize end-users to be able to clear the cache on CloudFlare with a single click.  

## How to Use  
1. [Install the module](https://www.youtube.com/watch?v=MgLaV0J_eLk&list=PLojRGd54eWTiK-0y8o5EBYVcCY2yzhTZk&index=4) like normal.  

2. The module will create a CloudFlare Cache link for you in the persona bar and add the module to the page for you.  

![CloudFlare Purge page](https://github.com/UpendoVentures/CloudFlarePurgeCache/blob/01.00.01/.github/Images/uvm-cfpc-persona-bar-menu-item.png)  

3. Update the module settings to add your ZoneID, API Key (token), and account e-mail address.  

![CloudFlare Purge Module Settings](https://github.com/UpendoVentures/CloudFlarePurgeCache/blob/01.00.01/.github/Images/uvm-cfpc-module-settings.png)  

4. Save the changes and you're up and running!  

5. Click the button to clear the cache.  

![CloudFlare Purge Cache Module](https://github.com/UpendoVentures/CloudFlarePurgeCache/blob/01.00.01/.github/Images/uvm-cfpc-main-view-01.png)  

If the settings are correct, you'll see a success message as illustrated below.

![CloudFlare Cache Purged](https://github.com/UpendoVentures/CloudFlarePurgeCache/blob/01.00.01/.github/Images/uvm-cfpc-success.png)  

If the settings are not correct, you'll an error instead.  

![CloudFlare Purge Cache Module Error](https://github.com/UpendoVentures/CloudFlarePurgeCache/blob/01.00.01/.github/Images/uvm-cfpc-failure.png)  

## How to Troubleshoot  
If you're running into issues, update the DotNetNuke.Log4Net.config file in the root of your website to have the Debug setting turned on like seen below.  

`<level value="Debug" />`  

You'll find the troubleshooting details logged in the log file for the current date in the following folder, as shown in the example below (requires file system access).    

`/Portals/_default/Logs/2020.09.09.log.resources`  

## Thank You  
Huge thanks to [David Poindexter](https://github.com/david-poindexter) and [Daniel Valadas](https://github.com/valadas) for getting this first release ready.  