Functions As a Service are useful
- they scale automatically by default
- they are cheap: FAAS are the lowest cost option for asynchronous jobs like writing to a database
- they are easy to manage: The cloud provider manages all updates from OS up through the code runtime so all patches to the version of node selected on launch will be applied. If the node version selected reaches end of life we will be warned the FAAS will be decomissioned

We want our infrastructure configurations to be specified in code so we can spin systems up and down based on the recorded command set

We don't want to struggle with arcane cloud config documents or spend a lot of time manually provisioning things in the cloud admin interface

We want a local development environment that mirrors the cloud env to write and test code in

We want to be able to quickly duplicate a system so that all of its pieces are recreated separately in a new environment so we can spin up staging, test and development, etc..

The https://openjsf.org/projects/ backed Architect project is a tool to solve these problems. Similar to the serverless project https://www.serverless.com/ Architect was created initially focused on node.js development. It was one of the first tools to scaffold equivalent local development environments for systems using the cheap, high scale, managed cloud tools like AWS Lambda/DynamoDB.

The quickstart https://arc.codes/docs/en/get-started/quickstart shows you how to get up and running:

Gotchas:
The app.arc yml file at the root of the generated project is the file that contains all your infrastructure definitions. The default one created specifies region of us-west-2 but we want to run in us-west-1. It also specifies arm64 architecture which doesn't work in us-west-1 so that line should be removed.

FYI:
The architect scripts have to be run with very elevated permissions because they are creating new infra.

If something goes wrong during the process of automatically provisioning stuff with architect it will rollback everything it has created. You can see what it has done in the cloudformation section of the AWS admin console.

Example:
If you were creating a backend for a low traffic form that was writing to airtable and sending an email you would have the following arc file: