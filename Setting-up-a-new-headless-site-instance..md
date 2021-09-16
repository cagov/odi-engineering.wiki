
Setting up a WordPress to headless publishing system

Editor set up:
1. Create Pantheon site. 
* Create Pantheon account
* Create new site in the dashboard
* Use naming pattern domain-ca-gov (e.g. covid19-ca-gov, drought-ca-gov, cannabis-ca-gov)
* We are using sandbox sites for development and prototypes and coordinate hosting options for any production instances. 
* Add an admin account and use security protocols for establishing the admin password.
* Share admin access with another engineering person as a back up and document this in project archive.
* Set up SSH access so that you can push code.
* Add the domain to Airtable (ODI Engineering) to keep track of it.
* Add the domain to the project documentation. It's the login area for the whole team.
* Ask Chach or Zakiya for more information or a walkthrough of Pantheon as a tool.

dev-*.pantheonsite.io: Development database (maps to `development.*.ca.gov`)
live-*.pantheonsite.io: Production database (maps to `*.ca.gov` and `staging.*.ca.gov`)

2. Switch development instance to Git mode. Get the Git repo name.
3. Clone `cagov/____` repo. 
4. Add Pantheon git repo as a remote. 
5. Push code up to Pantheon. This will install our full WordPress publishing platform. This will have periodic upgrades and a maintenance pattern that we will follow for security updates, platform updates, and getting new features and bug fixes. The updates will be coordinated with PMs so that the editor workflows are not impacted.
4. 

Other resources
* Add new editors
* Editor training materials
