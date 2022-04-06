## Goals of this architecture pattern:

- Easy to update frontend and backend code independently
- Massively scalable data collection
- Automatic cross region backups of all data collected
- Ability to create secure endpoints for data retrieval from backend store
- Fast database query performance when containing millions of rows
- Ability to handle hundreds of thousands of simultaneous form submissions successfully

## 3D diagram


![undefined (1)](https://user-images.githubusercontent.com/353360/162052664-66c310af-72d9-46d7-a0ce-f2e968d24302.png)

## Flat version of same diagram

![undefined (2)](https://user-images.githubusercontent.com/353360/162052810-6630a7b9-d05c-4fe6-ae54-308e209bff8b.png)

## Diagram component summary:

### Code flow

- Site code consists of:
  - Design system components
  - Site HTML templates
  - Site HTML and javascript frontend form code
  - Site content in markdown
- Site code is stored in github
- Changes to staging branches deploy to staging environments which are duplicates of production environments
- Changes to main branches deploy to production environments
- Code deploys execute playwright end to end tests including accessibility reviews in a github action
- Successful tests run static site pregeneration and move files to S3 CDN source.

### Visitor interactions

- Visitors receive site content from CDN
- CDN is backed by region spanning static file host service AWS S3 or Azure equivalent
- Form submissions hit backend APIs which resolve to Function as a Service endpoints
- FaaS endpoints either AWS Lambda or Azure Functions scale horizontally by default and process form submissions by storing data in database
- FaaS compatible managed database AWS DynamoDB or Azure CosmosDB is used to store data from the FaaS endpoints
  - These databases has region spanning backups available and are designed to receive millions of writes and return queries from millions of rows quickly.

