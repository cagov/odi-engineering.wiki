[Setting up a new headless site instance ](https://github.com/cagov/odi-engineering/wiki/Setting-up-a-new-headless-site-instance)  > Set up a new FaaS service

1. Get Azure access 

1. Create Function App
    - Function App > Create
  
    - on Basics tab, enter the following:

        |field|service|
        |-------|-------|
        |Subscription| CDT/ODI Development<sup>1</sup>  |
        |Resource Group|  RG-ODI-Sandbox<sup>2</sup> | 
        |Function App name | FA-GO-WORDPRESS-TO-GITHUB-{SITE-SLUG}-CA-GOV| 
        |Publish |  Code| 
        |Runtime stack | Node.js| 
        |Version|  14 LTS| 
        |Region | West US| 

    - Ignore the other tabs. 

    - Click Review & Create 

    - Click Create

2. Add code to Azure 

    - Go to FA-GO-WORDPRESS-TO-GITHUB-{SITE-SLUG}-CA-GOV > Deployment Center

    - Choose Source: GitHub

    - Authorize Github and add the services-github-to-wordpress-{SITE-SLUG} repo and branch

    - Generated GitHub actions .yml file will be committed to your services-github-to-wordpress-{SITE-SLUG}  repo.

    - Click save. 

    - Go to Azure MY APP > Functions > Click "Refresh" to see your functions.

3. Create application strings

    - Go to FA-GO-WORDPRESS-TO-GITHUB-{SITE-SLUG}-CA-GOV > Configuration.

    - Get the github email and token that you want to use; Make sure that user has write access to the target repo (@cagov/drought.ca.gov for example)

    - Add GITHUB_EMAIL GITHUB_NAME GITHUB_TOKEN and SLACKBOT_TOKEN

   

4. Troubleshooting 

   - Makes sure the .yml is partially in caps. Git won't see the difference necessarily. 
   - Make sure endpoint is enabled in endpoints.json. 
   - Try restart the service or redeploy if the service doesn't show any activity.

<sup>1</sup> Use _CDT/ODI Production_ for production sites.
<sup>2</sup> Use the Resource Group that is appropriate for your use case. 