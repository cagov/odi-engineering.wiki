# Set up PR preview sites

Interested in getting automatic site previews upon entering pull requests? This is your document.

This guide helps automate creation of static sites, for testing purposes, within AWS. We'll be using the following AWS services.

* AWS Certificate Manager
* AWS S3
* AWS Lambda

## Step 0: Know your subdomain

All of your PR preview sites will be hosted at a single subdomain. Typically, this will be a `pr.` prepended to your site's primary domain. We'll refer to this as the ***PR Subdomain*** throughout the rest of the document.

> For example: `pr.drought.ca.gov`.

## Step 1: AWS S3

We'll use this bucket to host all PR preview sites.

### Creating the bucket

Go to the [AWS S3 Console](https://s3.console.aws.amazon.com/s3/). Click *Create bucket*.

* Under **Bucket name**, enter your ***PR Subdomain***.

> For example: `pr.drought.ca.gov`.

* Under **AWS Region**, select *us-west-1*.
* Under **Copy settings from existing bucket**, choose `pr.drought.ca.gov` from the bucket chooser widget.
* Uncheck *Block all public access*. Then acknowledge the warning that pops up. We want this bucket to be publically accessible.

Leave all other defaults and click *Create bucket*.

### Setting up the bucket

You'll be back at the list of all buckets. Find your new bucket and click into it.

#### Static website settings

Click into the *Properties* tab. Go down to **Static website hosting**. Click *Edit*.

We need to turn on static website hosting. Select *Enable*. 

* Under **Index document**, enter `index.html`. 
* Under **Error document**, enter `error.html`. 

Leave all other defaults. Click *Save Changes*.

You'll be back at the **Properties** tab. Go back down to **Static website hosting**. Take note of the ***Bucket website endpoint***. We'll be using this URL later.

#### Permissions

Go back up and click the *Permissions* tab.

Under **Bucket policy**, click *Edit*. Enter the following snippet. 

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-PR-SUBDOMAIN/*"
        }
    ]
}
```

Ensure you replace `YOUR-PR-SUBDOMAIN` with your ***PR Subdomain***. 

> For example: `"Resource": "arn:aws:s3:::pr.drought.ca.gov/*"`.

Click *Save changes*.

#### Lifecycle rules

Go to the *Management* tab.

Under **Lifecycle rules**, click *Create lifecycle rule*.

* Under **Lifecycle rule name**, enter `File expiration`. 
* Under **Prefix**, enter `pr/`. 
* Under **Lifecycle rule actions**, select *Permanently delete noncurrent versions of objects*. 
* Under **Days after objects become noncurrent**, enter `90`. This will delete any files older than 90 days.

Click *Save*.

## Step 2: AWS Lambda

Let's set up the Lambda@Edge function. We'll eventually integrate this into CloudFormation.

Go to the [AWS Lambda console](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions). 

> Ensure you're in the `us-east-1` region. All Lambda@Edge functions for use in CloudFront must be added to the `us-east-1` region. Check top menu bar for a geography such as "N. Virginia"

### Creating the function

Go ahead and click *Create function*. If needed, select *Author from scratch*.

* Under **Function name**, add something descriptive.

> For example: `CloudFront-PR-Site-Redirects-For-Drought`

* Under **Execution role**, select *Use an existing role*. In the **Existing role** field that pop into view, select `service-role/Lambda-at-Edge-PR-site-redirects-for-CloudFront` from the drop-down menu.

> If you ever need to recreate this role, it's simple. Instead of using an existing role (per previous step), select *Create a new role from AWS policy templates*. Then under **Policy templates**, find and select *Basic Lambda@Edge permissions (for CloudFront trigger)*. Give it a name under **Role name**. That's it.

Click *Create function*.

### Editing the code

You'll now find yourself at the Lambda function's main page. 

* Under **Code source**, enter the following snippet into the default `index.js` file. You'll need to make one change, swapping the `domain` variable's value with the ***PR subdomain*** for your site. Drought is used here as an example.

```js
exports.handler = (event, context, callback) => {
    const request = event.Records[0].cf.request;
    const host = request.headers.host.find(i => i.key === 'Host');
    
    const domain = "pr.drought.ca.gov";
    const subdomain = host.value.substr(0, host.value.indexOf(`.${domain}`));
  
    // If we find a subdomain, rewrite the path to the appropriate S3 subfolder.
    if (subdomain && !request.uri.startsWith('/pr/')) {
        request.uri = '/pr/' + subdomain + request.uri;
    }
  
    // Return the modified request.
    callback(null, request);
};
```

> You're probably thinking, "Why can't we put the ***PR subdomain*** into an environment variable under **Configuration**? Because Lambda@Edge on Cloudfront doesn't support environment variables, that's why.

* Within the same code editor panel, click *Save* under the **File** menu. 

Still within the code editor, click *Deploy*.

### Publish a new version

Above the code editor, click into the *Versions* tab.

* Select *Publish new version*. 
* Don't worry about entering a description. Just click *Publish*.

Take note of the value that appears under ***Function ARN***. We'll be using this later.

## Step 3: AWS Certificate Manager

Let's configure our SSL certificate for our PR preview sites. Head over to [AWS Certificate Manager](https://console.aws.amazon.com/acm/home?region=us-east-1).

> Ensure you're in the `us-east-1` region. All SSL certificates for use in CloudFormation must be added to the `us-east-1` region.

> Find the menu: Look for "Request Certificates" or "List Certificates". It may be hidden behind a hamburger menu
![184675669-c3c9d611-cc7b-46fa-af0d-8a9b8f33c4dc](https://user-images.githubusercontent.com/149436/184927584-c3988d71-0382-4ae9-9f5c-61c8c7b28db0.png)
![184675666-741672d0-280a-4ff1-8e95-cfdc2682ce1f](https://user-images.githubusercontent.com/149436/184927603-4226ccbd-f6ab-4769-8f5e-f0c67a58a6a5.png)

* Use List Certificates to check if your certificate was already created. If not, request a Certificate.


### Request a certificate

* Click the orange *Request* button to create a new certificate.
* Under **Certificate type**, select *Request a public certificate*. 
* Click *Next*.
* Under **Domain names**, enter the domain name for your PR preview sites. This will typically be `pr.` appended to the production site's domain. 

> For example: `pr.drought.ca.gov`.

* Click *Add another name to this certificate*. Enter the wildcard version of the domain you just entered in the previous step by appending `*.`. 

> For example: `*.pr.drought.ca.gov`.

* We'll be using *DNS validation*, so ensure that's selected.
* Click *Request*.

You'll be directed to the default list of all certificates. Find your new certificate in the list. You should see a note under **Status** that says *Pending validation*. Click into it.

Under **Domains**, you'll see two entries for the domain names entered in previous steps. Both entries will have a corresponding ***CNAME name*** and ***CNAME value***. Take note of these values. We'll use this information in a later step to verify this certificate.

> There's a high likelihood these values will be the same for both entries in the **Domains** list. If so, you only need to take note of the one, repeated pair of CNAME name/value.

## Step 4. Set up the Cloudfront distribution

Next up, we need a Cloudfront distribution. 

### Create the distribution

Start out at the [Cloudfront console](https://console.aws.amazon.com/cloudfront/v3/home).

* Click *Create distribution*.
* Under **Origin domain**, enter the ***Bucket website endpoint*** from your S3 bucket's static website settings.

> For example: `pr.drought.ca.gov.s3-website-us-west-1.amazonaws.com`

> Note that the domain for the ***Bucket website endpoint*** differs slightly from the regular domain for the bucket, which you'd get by using auto-complete on this form. Careful!

* Under **View protocol policy**, select *Redirect HTTP to HTTPS*.
* At **Function associates**, for **Viewer request**, under **Function type**, select *Lambda@Edge*. For the **Function ARN**, enter the ***Function ARN*** for the published version of the Lambda function we created earlier in this guide. 

> It must specifically be the ARN our published version of the function, not the overall function.

Leave all other settings at default. Click *Create distribution*.

> We can't configure the **Alternate domain name** or **Custome SSL certificate** until after we've verified the SSL certificate we previously created in AWS Certificate Manager.

On the next screen for your distribution, take note of the ***Distribution domain name***. We'll need this soon.

> For example: `d1dnt089e54v0t.cloudfront.net`

## Step 5. Request CNAME records

Finally, we need to request some DNS changes from CDT. You can do this by submitting a ticket to our Help Desk at ODI. Look for examples titled "DNS request..." under Issues.

> Note: ODI Help Desk will submit this into CDT's "SNOW" system, which is how they refer to their ServiceNow instance.

Within this request, we need to ask for three new CNAME records. 

1. One CNAME record should have a key of the ***PR subdomain*** and a value matching the Cloudfront ***Distribution domain name***.
2. One CNAME record should have a key of the wildcard version of the ***PR subdomain***, with `*.` prepended. The value should be the same Cloudfront ***Distribution domain name***.
3. One CNAME record should match the ***CNAME name*** and ***CNAME value*** from our certificate in AWS Certificate Manager.

> If needed (unlikely), repeat step #3 for the second set of ***CNAME name*** and ***CNAME value*** from Certificate Manager.

Here's an example.

```
# Point the subdomain to Cloudfront.
Type: CNAME
Key: pr.drought.ca.gov
Value: d1dnt089e54v0t.cloudfront.net

# Point the wildcard subdomain to Cloudfront.
Type: CNAME
Key: *.pr.drought.ca.gov
Value: d1dnt089e54v0t.cloudfront.net

# Verify the certificate with the CNAME name/value provided by AWS Certificate Manager.
Type: CNAME
Key: _dcccbf7578aae660c3650b701d939a09.pr.drought.ca.gov.
Value: _c2b2db248d7ac4136e3d6b7413866c90.xtsdcrbgyf.acm-validations.aws.
```

## Step 6. Sit and wait.

We need to wait until CDT implements the domain changes. Specifically, check the new certificate in AWS Certificate manager to see if the status has changed from **Pending validation** to **Issued**. When that happens...

## Step 7. Set up SSL certificate in Cloudfront

Go back to our Cloudfront distribution.

* Click into the distribution we previously created here.
* Within the **General** tab, under **Settings**, click the *Edit* button.
* Under **Alternate domain name**, click *Add item*. Enter your ***PR subdomain***.

> For example: pr.drought.ca.gov

* Click *Add item* again. This time, enter the wildcard version of your ***PR subdomain***, prepended with `*.`.

> For example: *.pr.drought.ca.gov

* Under **Custom SSL certificate**, choose the certificate that matches the one we created within AWS Certificate Manager.

Click *Save changes*.

Wait for the distribution to distribute, which can take anywhere from 2 to 30 minutes. Eventually, your changes will be live!

## Step 8. Set up GitHub Action on your site repo

Check out [the workflow file](https://github.com/cagov/drought.ca.gov/blob/main/.github/workflows/eleventy_build_pr.yml) for PR sites within the Drought repo. Copy this into your own project. Just make sure to go over it in full, and replace any values specific to your site. Some example values that will need to be changed include the following.

* `AWS_S3_BUCKET` corresponds to your S3 bucket.
* `DISTRIBUTION` corresponds to your Cloudfront distribution's ID.
* `message` includes the ***PR subdomain*** twice.