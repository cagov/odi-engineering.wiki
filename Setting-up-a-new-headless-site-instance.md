## Setting up a WordPress to headless publishing system

### 1. Create Pantheon site. 
* Create [Pantheon](https://pantheon.io) account and [set up ssh access](https://pantheon.io/docs/ssh-keys) (first time only)
* Create new WordPress site in the [dashboard](https://dashboard.pantheon.io)
  * Use naming pattern `domain-ca-gov` (example: `covid19-ca-gov`, `drought-ca-gov`, `cannabis-ca-gov`)
  * We are using sandbox sites for development and prototypes and coordinate hosting options for any production instances. 
* Click the *Site Admin* button on the Pantheon Dashboard and follow instructions to initialize the the site.
  * Use security protocols for establishing the admin password.
* Switch development instance to Git mode. 

Pantheon has three environments, dev, test and live. We are using `dev` and `live`. (`test` is for integrations and site upgrades.)
* `dev-*.pantheonsite.io`: Development database (maps to `development.*.ca.gov`)
* `live-*.pantheonsite.io`: Production database (maps to `*.ca.gov` and `staging.*.ca.gov`)
  🗒️ Ask Chach or Zakiya for more information or a walkthrough of Pantheon as a tool.


### 2. Install CAGOV WordPress installer. (This section needs work)
3. Clone `cagov/____` repo. 
4. Add Pantheon git repo as a remote. 
5. Push code up to Pantheon. This will install our full WordPress publishing platform in the development environment.
4. Do any additional work as needed.
5. When ready, push code up through `test` to `live` instance and proceed with setting up the rest of the pipeline.

### 2. Document new site.
* Share admin access with another engineering person as a back up and document this in project archive.

  ❓ Can we create a group within LastPass to share admin passwords and/or instruct team on how to reset passwords using wp-cli and Pantheon db access?

* Add the domain to Airtable ([ODI Engineering](https://airtable.com/app4iTuAcKA6HZIJm/tbl4OuYcx6kQxMpsS/viweWJLwE7lvh4Kij?blocks=hide)) to help us keep an inventory of our services.
* Add the domain to the project documentation. This site becomes the login area for the whole content team.
* Tell whole team, and sign up for update notifications for the `cagov/____` repo to get updates.



### Other resources
* Add new editors
* Editor training materials


----

## Set up a new headless github repo
* Clone `@cagov/____` and push the code to a new repo that matches the public domain.
* `main` maps to the `*.ca.gov` instance
* `staging` maps to the `staging.*.ca.gov` instance
* `preview` maps to the dynamic preview rendering service (currently hosted on Azure FaaS as a microservice.)
* `development` maps to the `development.*.ca.gov` instance
* Long-term feature branches can have a descriptive working name and spin up additional buckets as needed.
* Ideally development work uses an github issue number as the prefix (example: `415/menu-development`)
* You can tag commits with `#xxx` to connect commits to issue tracking.
* Sometimes we have speedy development that's not issued. Either prefix with your initials and/or the date.
* It's okay to close Merged or Closed branches.

## Set up a new AWS bucket and publish the headless instance to AWS
* Get AWS account (and set up account with security protocols)
* Go to s3 management console
* Create new bucket (`US West (N. California) us-west-1`)
* Copy settings from similar bucket (example: cannabis.ca.gov)
* Permissions > Uncheck Block all public access 
* Set the bucket policy. You can copy this from an existing bucket and change the bucket name which appears once
* Edit bucket properties to enable static website hosting
  * Enter index.html as the default document
  * Once you enable static website hosting you will get a browseable domain for the bucket. You will use this when setting up cloudfront as the origin domain
* Make sure the branch you are deploying to contains or your deploy pipeline creates the appropriate robots.txt crawling preferences file. This should disallow all unless the site in question is a live production instance.

## Set up *.ca.gov domain. 
### 1. Set up AWS CloudFront 
* Log in to AWS and navigate to Services > CloudFront
* Create new CloudFront distribution
  * Choose your new S3 bucket as the origin and enter the browseable domain found in bucket website host settings as the origin domain. This will be in this format: headless.cannabis.ca.gov.s3-website-us-west-1.amazonaws.com
  * Make sure index.html is set as default root object
  * Other CloudFront default settings are fine, domain and certificate assignment for CloudFront are in the next section

### 2. Set up domain
* First request a certificate in AWS certificate manager
  * Choose to verify ownership via DNS
  * If we are allowed to use this .gov domain according to AWS a CNAME record file will be provided
  * If AWS doesn't have this domain on their .ca.gov allowed domain list the request will get blocked at this point and no CNAME verification record will be provided.
    * If this happens we need to open a support ticket with AWS and get the new domain added to the list of domains we are allowed to issue certs for.
  * When you have domain ownership verification CNAME details create a support request ticket for CDT using Service now. Chad has access and details to perform this step.
  * CDT will add the desired CNAME records and when they are present the new certificate requested from AWS will be available
  * You can add the domain to the cloudfront buckets list of CNAMEs it should respond to and choose the newly available security certificate associated with that domain.
* Then open a service now ticket for CDT to point traffic for that domain to the cloudfront instance. Provide the cloudfront domain in the ticket.

## Deploying to S3/CloudFront
- Create a git action by creating a yml file like https://github.com/cagov/cannabis.ca.gov/blob/main/.github/workflows/eleventy_build.yml#L38 that contains the steps: "Deploy to S3" and "invalidate"
- You need to add the AWS credentials to the github repo like in cannabis or drought. 

## CORS on S3/CloudFront
* Add a CORS policy to the S3 bucket in the Permissions section. Allow CORS access by desired domains via <b>GET</b>. Sample CORS policies <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html">here</a>
* Clear the CloudFront cache after every change 
* Adding the ability for CloudFront to return OPTIONS by editing the default behavior was also required. This is described at the end of the page linked below
* When retrieving from CloudFront follow <a href="https://aws.amazon.com/premiumsupport/knowledge-center/no-access-control-allow-origin-error/">these instructions</a> to make sure the headers are being forwarded as required to the origin. We have a CloudFront top level CORs policy that can be reused on distributions where CORS is required.
Here is an example of applying our custom CORS behavior to an existing CloudFront distribution: 
<img src="https://raw.githubusercontent.com/cagov/odi-engineering/main/docs/img/cors-aws-cloudfront-custom-behavior.png">



## Set up wordpress-to-github
* Clone `@cagov/wordpress-to-github` repo to `services-wordpress-to-github-{SITE-SLUG}`
* Edit `WordPressSync/endpoints.json` and add references to the github repos (main, staging and development)
* Submit PR
* Add settings to the `main`, `staging`, `development` and `preview` branches. To do this: 
1. copy `wordpress-to-github/schemas/wordpress-to-github-sample.config.json` into your project git repo in folder `wordpress` as `wordpress-to-github.config.json`. 
2. Update settings to link to the correct pantheon (WordPress) instance and target branches.
3. Install the latest version of the <a href="https://www.npmjs.com/package/@cagov/wordpress-to-github">wordpress-to-github package from npm</a> 

## Set up a new FaaS service
See [Set up a new FaaS service](https://github.com/cagov/odi-engineering/wiki/Set-up-a-new-FaaS-service)

------
The kinds of services we use for headless publishing are:
* wordpress-to-github: A trigger and recurring service that takes content changes from WordPress and saves them in a particular folder in a branch of a github repository.
* Preview service: A microservice endpoint that generates a rendered preview of draft WordPress content. Each endpoint uses a branch set as a `preview` branch, and uses a static generated site's 11ty build configuration to render the page with data from WordPress's autosave API. This service utilizes a share URL. On the WordPress side, a small custom plugin will be configured to point to this microservice, provided that the endpoint url is available through a setting.

### Upgrades and maintenance
We will have periodic upgrades and a maintenance pattern that we will follow for security updates, platform updates, and getting new features and bug fixes. The updates will be coordinated with PMs so that the editor workflows are not impacted. 


### Setting up WordPress to Github microservice

Requirements:

Azure configurations:

Code:

### WordPress to Github microservice usage

Every site that receives content updates in github from an external CMS has its own publishing middleware repository.

| Repo | middleware |
| ----------- | ----------- |
| <a href="https://github.com/cagov/cannabis.ca.gov">https://github.com/cagov/cannabis.ca.gov</a> | <a href="https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov">https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov</a> |
| <a href="https://github.com/cagov/digital.ca.gov">https://github.com/cagov/digital.ca.gov</a> | <a href="https://github.com/cagov/services-wordpress-to-github-digital-ca-gov">https://github.com/cagov/services-wordpress-to-github-digital-ca-gov</a> |

Each middleware repository has multiple branches which correspond to different Azure FaaS instances.

| middleware | branch | Azure Function |
| ----------- | ----------- | ----------- |
| <a href="https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov">https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov</a> | main | FA-GO-WORDPRESS-TO-GITHUB-CANNABIS-CA-GOV |
| <a href="https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov">https://github.com/cagov/services-wordpress-to-github-cannabis-ca-gov</a> | development | FA-GO-WORDPRESS-TO-GITHUB-CANNABIS-CA-GOV-DEV |
| <a href="https://github.com/cagov/services-wordpress-to-github-digital-ca-gov">https://github.com/cagov/services-wordpress-to-github-digital-ca-gov</a> | main | FA-GO-WORDPRESS-TO-GITHUB-DIGITAL-CA-GOV |
| <a href="https://github.com/cagov/services-wordpress-to-github-digital-ca-gov">https://github.com/cagov/services-wordpress-to-github-digital-ca-gov</a> | development | FA-GO-WORDPRESS-TO-GITHUB-DIGITAL-CA-GOV-DEV |

The repo and branch that the Azure Function uses for its deployment source are configured in the Azure Functions Deployment Center section.

Since the development branch of the cannabis publishing middleware repository does not touch the production branch of the frontend repository we can test changes there like installing new beta versions of underlying packages. We publish the main functionality of the middleware as https://www.npmjs.com/package/@cagov/wordpress-to-github. The highest numbered version as of 11/18/2021 has a beta tag. This will not be installed unless you specify ```npm install @cagov/wordpress-to-github@beta```.

The repository each middleware writes to and the CMS it pulls data from are configured in the WordPressSync/endpoints.json file in each middleware repo branch. This provides some helpful security so that source our destination write locations that could affect live sites cannot be modified without changing a middleware instance.

There is great documentation on the endpoints.json file structure in the <a href="https://github.com/cagov/wordpress-to-github/">https://github.com/cagov/wordpress-to-github/</a> readme.

The endpoints.json points to a repo, branch and wordpress config file. An example is: <a href="https://github.com/cagov/digital.ca.gov/blob/main/wordpress/wordpress-to-github.config.json">https://github.com/cagov/digital.ca.gov/blob/main/wordpress/wordpress-to-github.config.json</a> this file specifies the directories WordPress will write pages, posts and media to. This file may also include optional endpoints like redirects (https://github.com/cagov/cannabis.ca.gov/blob/staging/wordpress/config/wordpress-to-github.config.json#L13) which are retrieved and written to the github repo as well.

### Setting up a Preview rendering endpoint

Requirements:

Azure configurations:

11ty configurations:

Code: