# CloudFlare Purge Cache Module for DNN  
This open-source module allows you to authorize end-users to be able to clear the cache on CloudFlare with a single click.  

## How to Use  
1. [Install the module](https://www.youtube.com/watch?v=MgLaV0J_eLk&list=PLojRGd54eWTiK-0y8o5EBYVcCY2yzhTZk&index=4&t=18s) like normal.  

2. The module will create a CloudFlare Cache link for you in the persona bar and add the module to the page for you.  

IMAGE

3. Update the module settings to add your ZoneID, API Key (token), and account e-mail address.  

IMAGE

4. Save the changes and you're up and running!  

5. Click the button to clear the cache.  

IMAGE

If the settings are correct, you'll see an image like seen below.

IMAGE

If the settings are not correct, you'll an error instead.  

IMAGE

## How to Troubleshoot  
If you're running into issues, update the DotNetNuke.Log4Net.config file in the root of your website to have the Debug setting turned on like seen below.  

`<level value="Debug" />`

## Thank You  
Huge thanks to [David Poindexter](https://github.com/david-poindexter) and [Daniel Valadas](https://github.com/valadas) for getting this first release ready.  