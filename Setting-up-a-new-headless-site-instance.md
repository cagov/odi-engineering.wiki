## Setting up a WordPress to headless publishing system

Editor set up:
1. Create Pantheon site. 
* Create [Pantheon](https://pantheon.io) account
* Create new site in the [dashboard](https://dashboard.pantheon.io)
* Use naming pattern `domain-ca-gov` (example: `covid19-ca-gov`, `drought-ca-gov`, `cannabis-ca-gov`)
* We are using sandbox sites for development and prototypes and coordinate hosting options for any production instances. 
* Add an admin account and use security protocols for establishing the admin password.
* Share admin access with another engineering person as a back up and document this in project archive.
* Set up SSH access so that you can push code for updates. Updates in this workflow are manual.
* Add the domain to Airtable ([ODI Engineering](https://airtable.com/app4iTuAcKA6HZIJm/tbl4OuYcx6kQxMpsS/viweWJLwE7lvh4Kij?blocks=hide)) to help us keep an inventory of our services.
* Add the domain to the project documentation. This site becomes the login area for the whole content team.
* Ask Chach or Zakiya for more information or a walkthrough of Pantheon as a tool.
* Tell whole team, and sign up for update notifications for the `cagov/____` repo to get updates.

Pantheon has three environments, dev, test and live. We are using `dev` and `live`. (`test` is for integrations and site upgrades.)
* `dev-*.pantheonsite.io`: Development database (maps to `development.*.ca.gov`)
* `live-*.pantheonsite.io`: Production database (maps to `*.ca.gov` and `staging.*.ca.gov`)

2. Switch development instance to Git mode. Get the Git repo name.
3. Clone `cagov/____` repo. 
4. Add Pantheon git repo as a remote. 
5. Push code up to Pantheon. This will install our full WordPress publishing platform in the development environment.
4. Do any additional work as needed.
5. When ready, push code up through `test` to `live` instance and proceed with setting up the rest of the pipeline.

### Upgrades and maintenance
We will have periodic upgrades and a maintenance pattern that we will follow for security updates, platform updates, and getting new features and bug fixes. The updates will be coordinated with PMs so that the editor workflows are not impacted. 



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
* Set the bucket policy

## Set up cloudfront

## Set up domain
* Create a support request ticket

## Set up wordpress-to-github
* Clone `@cagov/wordpress-to-github` repo
* Edit `WordPressSync/endpoints.json` and add references to the github repos (main, staging and development)
* Submit PR
* Add settings to the `main`, `staging`, `development` and `preview` branches. To do this: 
1. copy `wordpress-to-github/schemas/wordpress-to-github-sample.config.json` into your project git repo in folder `wordpress` as `wordpress-to-github.config.json`. 
2. Update settings to link to the correct pantheon (WordPress) instance and target branches.

## Set up a new FaaS service
* Get Azure access
* Get authentication information from Carter
* A sample authentication file is here: `_____`.

The kinds of services we use for headless publishing are:
* wordpress-to-github: A trigger and recurring service that takes content changes from WordPress and saves them in a particular folder in a branch of a github repository.
* Preview service: A microservice endpoint that generates a rendered preview of draft WordPress content. Each endpoint uses a branch set as a `preview` branch, and uses a static generated site's 11ty build configuration to render the page with data from WordPress's autosave API. This service utilizes a share URL. On the WordPress side, a small custom plugin will be configured to point to this microservice, provided that the endpoint url is available through a setting.

### Setting up WordPress to Github microservice

Requirements:

Azure configurations:

Code:

### Setting up a Preview rendering endpoint

Requirements:

Azure configurations:

11ty configurations:

Code: