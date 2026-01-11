# Documentation
- see google organization deletion in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/v20240407/docs/google-cloud-onboarding.md
- moved to https://github.com/ObrienlabsDev/blog/blob/main/google-cloud-onboarding.md

# Architecture
- see my https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/Architecture
- moved to below

# Architecture
The SSC/GCP KCC Landing Zone is a collection of packages that together deploy a core landing zone along with 1 or more client landing zones around a shared VPC and service projects.

Branch

![image](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/63f61504-8cdb-4409-ac7e-271673689478)


## Links
- Mandiant/Chronicle (Security Operations) - https://github.com/ObrienlabsDev/blog/issues/158
- see diagrams in https://github.com/ssc-spc-ccoe-cei/gcp-documentation/tree/main/Architecture/img
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/737
- slide 7 of https://docs.google.com/presentation/d/1Ztqn7G2rWFlssVwC7r5Xl-WFSFCbVo6MoHJffrXScmw/edit#slide=id.g18837ac3d5a_0_0
- older LZ V1 proposed architecture - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/dev/solutions/landing-zone/architecture.md#low-level-zoning-diagram
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/architecture.md

# Inventory

## Landing Zone GCP Services Inventory

<img width="1191" alt="Screenshot 2024-02-19 at 22 22 11" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/35afe8a2-7a84-4b04-9967-f5b757b1fe9a">


## Landing Zone Package Dependencies

These are the dependencies on the Landing Zone packages in https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions.
There are direct/deploy-time and indirect/runtime dependencies (required/optional).  The following diagram is the direct dependences.
For example the hub-env deployment needs the networking-sa service account defined in core-landing-zone.
An example of a indirect optional package is the org-policies folder in any package - it is optional for development but recommended for production.

- core-landing-zone https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/core-landing-zone
- client-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-setup
- client-landing-zone - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-landing-zone
- client-project-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-project-setup
- guardrails - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/guardrails



```mermaid
graph LR;
    style LZV2 fill:#44f,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    %% mapped and documented
    project/hub-env-->core-landing-zone;
    client-setup;
    client-setup-->dns-project;
    client-setup-->kcc-management-project;
    client-landing-zone-->client-setup;
    client-project-setup-->client-landing-zone;
    client-project-setup-->client-management-project;
    gatekeeper-policies;

    kcc-management-project;
    core-landing-zone-->kcc-management-project;
    dns-project-->core-landing-zone;
    logging-project-->core-landing-zone;
    client-management-project-->client-setup;
    host-project-->client-landing-zone;
    

```
[mermaid - diagrams as code](https://mermaid-js.github.io/mermaid/#/flowchart?id=graph)

### Full client package structure
<img width="919" alt="Screenshot 2024-02-13 at 23 20 41" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/6def5dd9-89c7-4180-9a52-999675298978">

### Package: core-landing-zone
#### Log Sinks
<img width="696" alt="Screenshot 2024-01-31 at 11 46 20" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/5da7bcc3-dac3-4edb-82d2-11c903cc7902">

### Package: client-setup
https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/onboarding-client.md#add-client-setup-package

### Package: client-landing-zone
https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/blob/main/docs/landing-zone-v2/onboarding-client.md#add-the-client-landing-zone-package 

- Note: PSC forwarding rule gcloud addition https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/823


**Resource manager view** for combined (core-landing-zone, client-setup and client-landing-zone)

<img width="1553" alt="Screenshot 2024-02-13 at 13 34 26" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/5dc26d24-9ed5-4d5b-be5d-535c554e94df">

## Package: client-project-setup
- client-project-setup - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/solutions/client-project-setup

## Package: projects/hub-env
- IaaS security - not serverless Firewall Plus

## Package: gatekeeper-policies

# Alternative Landing Zones
- see all CSP landing zones known in https://github.com/orgs/CloudLandingZone/repositories?type=all
- Public Sector PBMM Landing Zone V3 (Terraform) based on the TEF V4 (202403+) https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding off https://github.com/terraform-google-modules/terraform-example-foundation see https://cloud.google.com/architecture/security-foundations

- Managed by SSC Public Sector PBMM Landing Zone V2 (Kubernetes Config Controller) (202205+) - https://github.com/ssc-spc-ccoe-cei/gcp-documentation/blob/main/Landing%20Zone%20Operations/Building.md
- Public Sector PBMM Landing Zone V2 (Kubernetes Config Controller) (202205+) - https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/tree/main/docs/landing-zone-v2
- Public Sector PBMM Landing Zone V1 (Terraform) based on the TEF V1 (deprecated 202403) - https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/tree/main/z_2024_v020_pre_tef_v4


# Onboarding
- see my https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/Onboarding
- moved to below

use https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/DevOps

# Onboarding Procedures
## Google Workspace or Cloud Identity Accounts for Organization Onboarding
- https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/v20240407/docs/google-cloud-onboarding.md

## Quota Increase

By default, a Billing Account can only be linked to a certain number of projects, based on a variety of factors. A temporary workaround is to create additional billing accounts to get quota per account - or associate an existing billing account from another organization - see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-onboarding.md#onboarding-category-3b1-3rd-party-email-account---3rd-party-aws-route53-domain-validation---reuse-existing-billing-account

#### Billing Quota
- default 5 per billing account - add 10-20 at a time
https://support.google.com/code/contact/billing_quota_increase

#### Project Quota
- default 12-50 per organization - add 20-50 at a time
https://support.google.com/code/contact/project_quota_increase

To submit a quota increase follow the next steps:
* try to ask for under 50 at a time - as 50 is the verification point where the automated approval may not kick in - try for 20-30
* Fill out the billing quota increase from the default 5 directly via https://support.google.com/code/contact/billing_quota_increase
* or
* Create (at least) 5 projects, or more, under the folder created in the GCP validation steps section.
* On the left menu, go to Billing and select “My Projects”. Notice that the last project has billing disabled.
* In the Actions column, click the "More Actions" (3 dots) icon corresponding to the project. Select “Change Billing”. 

<img width="1670" alt="Screen Shot 2022-06-05 at 11 04 01" src="https://user-images.githubusercontent.com/24765473/172057176-2b2d3ba4-63e4-417c-80f8-ea04001920e3.png">

* Select a Billing account and click “Set Account”.

<img width="513" alt="Screen Shot 2022-06-05 at 11 04 32" src="https://user-images.githubusercontent.com/24765473/172057181-132ecd4e-8cc7-42d9-a1cb-1c585c8a3472.png">

* The following message will appear. Select “Request Quota Increase”. 

<img width="555" alt="Screen Shot 2022-06-05 at 11 04 39" src="https://user-images.githubusercontent.com/24765473/172057185-ad218feb-6187-4846-b407-f0aeffc1782f.png">

* Provide the required information and submit the quota increase request.

<img width="1663" alt="Screen Shot 2022-06-05 at 11 05 45" src="https://user-images.githubusercontent.com/24765473/172057188-1260a4f6-82b3-4d9c-b156-654678f1ff9a.png">

<img width="1660" alt="Screen Shot 2022-06-05 at 11 05 55" src="https://user-images.githubusercontent.com/24765473/172057198-860fa182-e4b7-487d-9ba5-9f944dcf76be.png">

Instead of submitting a Quota Increase request, you can also create another Billing Account.
* Go to Billing, select “My Billing Accounts” and click “Create Account”.
* Provide the payment information required.

<img width="1665" alt="Screen Shot 2022-06-05 at 11 24 46" src="https://user-images.githubusercontent.com/24765473/172058013-9aa6fac3-58de-441a-8c76-2ba17f0cd95f.png">

<img width="1667" alt="Screen Shot 2022-06-05 at 11 25 16" src="https://user-images.githubusercontent.com/24765473/172058016-6d6e8cfd-37a6-48eb-87c1-1e6e820369a3.png">

### Increasing Quotas
Ask for 20 from the default 5 for project/billing association - create 6 projects and assign billing on the 6th to get the popup.
Select "paid services" and you will get approved in 3 min in most cases.
For example

Fill out the form - note the paid services and less than 50 request

Usually you get 2 emails - the request and the response - lately we recieve just the response for billing/quota within 3 min.  This is on an account that has been on past the 90 day credit period and with previously approved requests

<img width="1284" alt="Screen Shot 2022-11-16 at 12 33 15" src="https://user-images.githubusercontent.com/24765473/202252196-9fb40c72-bb52-40c0-827a-aa6f545c600a.png">

## Cloud Identity License Increases
By default your organization receives 50 licences for Cloud Identity Free edition.  This will increase to 100 if you purchase services like Google Workspaces.  If you require more than 50 or 100 licences and/or are prototype identity federation you can request more licenses by filling out the following form from your admin console.

- I could have used a support case instead (don't think the client has a support contract yet) - next time
- https://console.cloud.google.com/support/createcase/v2?project=biometric-ol

Navigate to admin | billing | subscriptions

<img width="1562" alt="Screenshot 2023-05-18 at 4 45 21 PM" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/94715080/aefbd7fb-43a3-4a4c-b5b1-d64566f0a648">

- click on the link in "Learn More"
- <img width="1444" alt="Screenshot 2023-05-18 at 4 46 04 PM" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/94715080/c8508c90-8d35-468a-929a-098ccbf20bed">

- https://admin.google.com/ac/billing/subscriptions/i9T-sfdXnZik1HvrbBnqZA
- https://support.google.com/cloudidentity/answer/7295541?hl=en
- Learn More | Increase your user cap | Fill out this form
- https://support.google.com/a/contact/cloud_id_increase

The process will take around 1 hour - you may get asked for verification of your request.



# Billing
- from https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-onboarding.md#billing
- discussion https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/659

## Billing Export
- see [https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/292](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/292)
- see BAA requirement for shared billing - [https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/255](https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/255)
- [Verify billing quota first](#quota-increase)
## Billing Summary

- Type 1: shared billing account where account owner in other org adds the super admin account in this org as a Billing Account Administrator and/or Billing Account User where normal [IAM inheritance into Billing](https://cloud.google.com/billing/docs/how-to/billing-access) is not done due to security separation.  In this case the target service account must have a copy of it's Billing Account User role also set on the billing page under the org "NONE SELECTED".
- Type 2: direct billing credit card on this account (all tests above so far are this case)
State of billing id associations for type 2 are the following (this one is for the guardrails install https://github.com/canada-ca/accelerators_accelerateurs-gcp/issues/47) - notice that the terraform service account is in the list as well as the user super admin account.

<img width="1412" alt="Screen Shot 2022-09-17 at 08 28 26" src="https://user-images.githubusercontent.com/24765473/190856982-365c23f0-110d-43f2-8cf9-b9b7e8d6f4ea.png">

### Shared Billing Accounts

<img width="908" alt="_gcp_shared_billing_use_cases" src="https://user-images.githubusercontent.com/94715080/192614537-c5c144e0-9834-402f-9755-3d22d00cc888.png">


TL;DR; Shared billing accounts do not get shared IAM roles - they need to be set separately

We need a workaround (see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/177 ) for the fact that if the billing account is of type "shared" - owned by a source organization where it comes in under the target organization as "Non Selected, ID=0" then any service account created will not get inherited links from IAM set in Billing - these like Billing Account User - need to be set manually.  The workaround is currently manual - set the billing role directy in Billing on the shared account.
See IAM Role inheritance into Billing Roles in https://cloud.google.com/billing/docs/how-to/billing-access


Example 
```
michael@cloudshell:~$ gcloud config set project gcp-zone-landing-stg
Updated property [core/project].
michael@cloudshell:~ (gcp-zone-landing-stg)$ export PROJECT_ID=$(gcloud config list --format 'value(core.project)')
michael@cloudshell:~ (gcp-zone-landing-stg)$ export ORG_ID=$(gcloud projects get-ancestors $PROJECT_ID --format='get(id)' | tail -1)
michael@cloudshell:~ (gcp-zone-landing-stg)$ export SA_PREFIX=tfsa-example
michael@cloudshell:~ (gcp-zone-landing-stg)$ gcloud iam service-accounts create "${SA_PREFIX}" --display-name "Terraform example service account" --project=${PROJECT_ID}
Created service account [tfsa-example].
michael@cloudshell:~ (gcp-zone-landing-stg)$ export SA_EMAIL=`gcloud iam service-accounts list --project="${PROJECT_ID}" --filter=tfsa --format="value(email)"`
michael@cloudshell:~ (gcp-zone-landing-stg)$ echo $SA_EMAIL
tfsa-example@gcp-zone-landing-stg.iam.gserviceaccount.com

check existing roles
michael@cloudshell:~ (gcp-zone-landing-stg)$ gcloud organizations get-iam-policy $ORG_ID --filter="bindings.members:$SA_EMAIL" --flatten="bindings[].members" --format="table(bindings.role)"

Set the billing role
gcloud organizations add-iam-policy-binding ${ORG_ID}  --member=serviceAccount:${SA_EMAIL} --role=roles/billing.user

check again

michael@cloudshell:~ (gcp-zone-landing-stg)$ gcloud organizations add-iam-policy-binding ${ORG_ID}  --member=serviceAccount:${SA_EMAIL} --role=roles/billing.user
Updated IAM policy for organization [925207728429].
...
michael@cloudshell:~ (gcp-zone-landing-stg)$ gcloud organizations get-iam-policy $ORG_ID --filter="bindings.members:$SA_EMAIL" --flatten="bindings[].members" --format="table(bindings.role)"

ROLE: roles/billing.user
```
It may take a couple min to show in IAM

<img width="1434" alt="Screen Shot 2022-09-18 at 19 01 36" src="https://user-images.githubusercontent.com/24765473/190931947-eed320aa-77af-440d-bfa2-0c944c6a3fa9.png">

Checking billing on the shared account

expected on billing accounts belonging to this org - via IAM inheritance in billing
<img width="1737" alt="Screen Shot 2022-09-18 at 19 04 02" src="https://user-images.githubusercontent.com/24765473/190931997-e6cc1729-1046-4a49-835a-bfa86d25c09b.png">

not expected on billing accounts shared from other orgs
<img width="1738" alt="Screen Shot 2022-09-18 at 19 04 49" src="https://user-images.githubusercontent.com/24765473/190932022-f0e48504-9e95-4bba-aff6-8cf18e76eb26.png">

Workaround - set manually
<img width="1733" alt="Screen Shot 2022-09-18 at 19 18 21" src="https://user-images.githubusercontent.com/24765473/190932409-a1541bc3-f1b6-4ff2-9f5f-e491ab9774de.png">

ref https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/177

## Change Organization associated with a Billing Account ID - optional non-shared use case
For most cases we do not modify the original owning organization on a particular billing account.  When we want to distributed this BID (billing ID) to other organizations in the form of project/billing associations - we do this via the Cloud Identity roles "Billing Account Administrator" - which can also assign "Billing Account User" roles to service accounts or just "Billing Account User".  The identity user or SA in the receiving org can then switch projects to this shared billling account.


However there is a way to move a billing account (not recommended for cloud brokerage shared billing client organizations).
When the organization admin role is assigned in the BID owning org to the organization admins / billing account admins in the target or sub-orgs (remember all organizations are flat - but they can appear as sub-orgs via subdomains).

<img width="1208" alt="Screenshot 2023-03-09 at 16 53 02" src="https://user-images.githubusercontent.com/24765473/224168638-81a29a67-9155-4a41-bcbd-42d340a6040d.png">

In the "Billing Account Management" view - select "Change Organization" and select one of the sub-orgs like below

<img width="1732" alt="Screenshot 2023-03-09 at 16 52 24" src="https://user-images.githubusercontent.com/24765473/224168540-7188bcdd-dc79-4360-a8d8-9a3096d7ef37.png">

Moving the billing account between organizations is usually reserved for full organization migration.

# GCP Account Shutdown Scenarios
- Note: billing accounts and shared billing accounts cannot be deleted - they can be removed from an org by removing the "Billing Account Administrator" role for other organization super admins (not the current owned billing project for this org)
- see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/main/docs/google-cloud-onboarding.md#shared-billing-accounts
- Summary: delete the project to ensure resources are shutdown
- Disabling billing will remove billable
- 
## GCP Project Deletion
There are 4 scenarios to start
   1 - project(s) deletion - https://cloud.google.com/resource-manager/docs/creating-managing-projects#shutting_down_projects
   2 - project migration to another organization - https://cloud.google.com/resource-manager/docs/project-migration and https://cloud.google.com/resource-manager/docs/moving-projects-folders
   3 - project backup/restore (at the GCP service level using GCE snapshot for example, or if the services were raised using gcloud/terraform/kcc deployment scripts)
   4 - disassociate billing on the project

### Project Initial State
- two organizations (gcp.zone - org with the project to be deleted) and (landing.gcp.zone - org owning the shared billing account)
- Shared billing account from landing.gcp.zone to gcp.zone org via Billing Account Administrator role
- https://console.cloud.google.com/billing?organizationId=962342543445&supportedpurview=project
- <img width="1567" alt="Screen Shot 2022-10-27 at 11 47 52 AM" src="https://user-images.githubusercontent.com/94715080/198337481-6438aa3a-064c-48be-a446-3f5da0a79203.png">
- Project to be deleted in gcp.zone associated with landing.gcp.zone billing
- https://console.cloud.google.com/billing/projects?organizationId=925207728429&supportedpurview=project
- <img width="1561" alt="Screen Shot 2022-10-27 at 11 50 22 AM" src="https://user-images.githubusercontent.com/94715080/198338080-861d7b38-9e1a-40ce-ae39-2365c146de02.png">
- Current bill was running a total of $85 for clouddeploy-gz over this month
- <img width="1470" alt="Screen Shot 2022-10-27 at 11 55 01 AM" src="https://user-images.githubusercontent.com/94715080/198339235-1fd91a64-da03-47b5-83c3-f931ebfd6868.png">


### Project Deletion
- notice that project clouddeploy-gz is assocated with the billing account 0127C1-...-EA25D6 from another org - the goal is to shutdown completely the project and disassociate billing so no more charges occur
- We navigate to the project in the owning organization and delete the project - starting a 30day cycle where it can be reactivated
- follow https://cloud.google.com/resource-manager/docs/creating-managing-projects#shutting_down_projects
- Quote "If the project has a billing account associated with it, that association is broken, and isn't reinstated if the project delete operation is canceled. After 30 days, the project is fully deleted."
- via https://console.cloud.google.com/cloud-resource-manager?organizationId=925207728429&supportedpurview=project
- <img width="1568" alt="Screen Shot 2022-10-27 at 11 58 03 AM" src="https://user-images.githubusercontent.com/94715080/198339978-9a37427e-c221-4e58-9b00-8ef54eb10577.png">
- hit delete on selected project
- <img width="1583" alt="Screen Shot 2022-10-27 at 12 01 37 PM" src="https://user-images.githubusercontent.com/94715080/198340833-b538484d-4a34-49e9-9d56-322c7bc535f0.png">
- wait -w e will check out removing/disassociating biling first below 
- Back up from removing billing - we readded billing back and will delete the project
- <img width="1578" alt="Screen Shot 2022-10-27 at 12 28 35 PM" src="https://user-images.githubusercontent.com/94715080/198346734-8e2e5419-b410-4aba-ac2f-1fa31f6a1cf5.png">
- <img width="1511" alt="Screen Shot 2022-10-27 at 12 29 57 PM" src="https://user-images.githubusercontent.com/94715080/198347011-5f8f7009-6cbd-4bca-928f-3b3475cecdda.png">
- Project "clouddeploy-gz" is now shut down and scheduled to be deleted after Nov 26, 2022.
- <img width="1563" alt="Screen Shot 2022-10-27 at 12 30 49 PM" src="https://user-images.githubusercontent.com/94715080/198347190-dd91ef07-631b-41f5-bf97-e06f59d32cca.png">
- nothing off the billing page anymore
<img width="1561" alt="Screen Shot 2022-10-27 at 12 31 13 PM" src="https://user-images.githubusercontent.com/94715080/198347257-18d89a25-fa8c-4532-a4b1-e31f7cc368ff.png">
- Restoring the project to test billing association state
- <img width="1545" alt="Screen Shot 2022-10-27 at 12 38 00 PM" src="https://user-images.githubusercontent.com/94715080/198348718-229d1bed-91f1-4891-80e3-40f5e67d51d7.png">
- in this scenario the project comes back up with the previous shared billing reassociated (note: super admin user only can do this)
<img width="1558" alt="Screen Shot 2022-10-27 at 12 39 09 PM" src="https://user-images.githubusercontent.com/94715080/198348961-912884f5-0781-48dc-8691-9134c969d3b7.png">
- GCE is not fully available yet - as you cannot reuse that billing account
<img width="1554" alt="Screen Shot 2022-10-27 at 12 41 33 PM" src="https://user-images.githubusercontent.com/94715080/198349467-92f6155f-523c-4796-ac6e-d095c2dff99f.png">
- switch billing to another shared account
<img width="1554" alt="Screen Shot 2022-10-27 at 12 43 21 PM" src="https://user-images.githubusercontent.com/94715080/198349828-6ac1200a-9a12-4e30-972a-c51c4eed9080.png">

<img width="1557" alt="Screen Shot 2022-10-27 at 12 44 17 PM" src="https://user-images.githubusercontent.com/94715080/198350017-be4939eb-1096-43fa-82fe-60fc89e25c5d.png">
- switch back
<img width="1564" alt="Screen Shot 2022-10-27 at 12 45 26 PM" src="https://user-images.githubusercontent.com/94715080/198350257-eb195fb3-17a3-40a9-ace1-628468b45137.png">
- VMs can be created in the restored project
- <img width="1559" alt="Screen Shot 2022-10-27 at 12 46 41 PM" src="https://user-images.githubusercontent.com/94715080/198350493-8c507f6c-ee67-4119-8eee-58e498824383.png">
- instance up - we will check that it is not in asset inventory (no billing) after re-deleting the project
<img width="1568" alt="Screen Shot 2022-10-27 at 12 47 18 PM" src="https://user-images.githubusercontent.com/94715080/198350630-2a4d4247-113c-402a-86ce-7289472f4bd8.png">
- asset inventory before
- <img width="1564" alt="Screen Shot 2022-10-27 at 12 49 06 PM" src="https://user-images.githubusercontent.com/94715080/198350976-fcade243-ad8c-4b92-8885-02ea5a94ce67.png">
- delete project
- <img width="1555" alt="Screen Shot 2022-10-27 at 12 49 40 PM" src="https://user-images.githubusercontent.com/94715080/198351068-4b53a790-61b6-4319-8851-5405b0931817.png">
- <img width="1562" alt="Screen Shot 2022-10-27 at 12 49 55 PM" src="https://user-images.githubusercontent.com/94715080/198351112-85eee3c8-5482-43be-a45d-9a215ca36c26.png">
- we still show in asset inventory at the project level
<img width="1562" alt="Screen Shot 2022-10-27 at 12 50 48 PM" src="https://user-images.githubusercontent.com/94715080/198351278-b3c4fcca-e5f5-4401-b9fd-ec36d35b1922.png">
- and at the org level (3 + 1 vms)
<img width="1562" alt="Screen Shot 2022-10-27 at 12 51 36 PM" src="https://user-images.githubusercontent.com/94715080/198351409-a626d900-9db0-4b60-bc1d-f7a56d8bfd37.png">
- the project though is in a 30 day restore state but not in billing - Asset inventory shows current and deleted (30 day window) resources
- the source of truth is the billing page
- no clouddeploy-lz project in billing
<img width="1495" alt="Screen Shot 2022-10-27 at 12 53 08 PM" src="https://user-images.githubusercontent.com/94715080/198351690-4feef05e-0e51-40c1-986e-3a2bdfa0a933.png">



I will add gcloud scripting shortly



### Billing Account Disassociation
- Alternatively disable billing on the project without deleting it - in billing (project will be both deleted and visible in IAM this way)
- <img width="1554" alt="Screen Shot 2022-10-27 at 12 03 34 PM" src="https://user-images.githubusercontent.com/94715080/198341249-2f4b6cba-3dac-41cf-a60a-bd914be7c06e.png">
- or select billing on the dropdown in resource manager
- <img width="1567" alt="Screen Shot 2022-10-27 at 12 04 11 PM" src="https://user-images.githubusercontent.com/94715080/198341370-876742f5-dc85-4718-a006-dfc1771d70cc.png">
- <img width="1559" alt="Screen Shot 2022-10-27 at 12 05 08 PM" src="https://user-images.githubusercontent.com/94715080/198341564-792b6cac-140b-42d0-955f-1e0466092609.png">
- <img width="1567" alt="Screen Shot 2022-10-27 at 12 05 19 PM" src="https://user-images.githubusercontent.com/94715080/198341603-13283261-9587-482e-80b2-727778107b90.png">
- <img width="1521" alt="Screen Shot 2022-10-27 at 12 05 42 PM" src="https://user-images.githubusercontent.com/94715080/198341688-4779b613-fd8a-42a6-bb71-314415a78138.png">
- disable billing "When you disable billing, any billable activity of your services will stop, your billable resources may be deleted, and your application may stop functioning."
- <img width="1556" alt="Screen Shot 2022-10-27 at 12 06 30 PM" src="https://user-images.githubusercontent.com/94715080/198341871-7842cb69-e473-447b-991c-0f628f0a23cc.png">
- Billing is disabled
- <img width="1552" alt="Screen Shot 2022-10-27 at 12 07 32 PM" src="https://user-images.githubusercontent.com/94715080/198342093-431ce912-c165-4399-ac99-37e454d9ccd0.png">
- Project is still there but services are shutdown (almost the same as project deletion)
- <img width="1564" alt="Screen Shot 2022-10-27 at 12 08 42 PM" src="https://user-images.githubusercontent.com/94715080/198342340-151ee49c-67e8-4409-a2da-aed4c6afb7fa.png">
- Only default/uncharged services are still up in IAM - Asset Inventory
- <img width="1560" alt="Screen Shot 2022-10-27 at 12 10 36 PM" src="https://user-images.githubusercontent.com/94715080/198342777-c01807ae-d8e3-4310-8975-8beca8825b2e.png">
- You can still shell into your project
- <img width="1567" alt="Screen Shot 2022-10-27 at 12 11 56 PM" src="https://user-images.githubusercontent.com/94715080/198343026-af3611ea-ffe3-4233-8449-5ea8955749c4.png">
- But you cannot create billable resources - where we used to run a double GKE cluster - we cannot create GCE VMs or use GKE for example
- <img width="1580" alt="Screen Shot 2022-10-27 at 12 12 59 PM" src="https://user-images.githubusercontent.com/94715080/198343291-e66aaf32-f2be-4358-900e-16ba476b9ed4.png">
- <img width="1570" alt="Screen Shot 2022-10-27 at 12 13 14 PM" src="https://user-images.githubusercontent.com/94715080/198343342-96c8b6b6-50f9-4518-ac2d-f4cc7a7b1413.png">
- either way - the project is deleted - whether you delete it or remove billing - both remove billing and place the project in "resources pending deletion"
- <img width="1573" alt="Screen Shot 2022-10-27 at 12 18 20 PM" src="https://user-images.githubusercontent.com/94715080/198344508-f67be407-de86-47df-9f23-e30135246f56.png">

## Undeleting a Project
- see https://support.google.com/googleapi/answer/6251787?hl=en#zippy=%2Crestore-a-project
- Note that even though I have project creator and deleter roles on my SA - I cannot undelete a previously deleted or billing associated project without adding resourcemanager.projects.undelete or owner
<img width="1568" alt="Screen Shot 2022-10-27 at 12 15 42 PM" src="https://user-images.githubusercontent.com/94715080/198343914-d025ee2b-43a9-4bd1-8888-2e6b6efbfc43.png">
- goto resources pending deletion at the end of resource manager in IAM
<img width="1565" alt="Screen Shot 2022-10-27 at 12 16 55 PM" src="https://user-images.githubusercontent.com/94715080/198344190-1e4c16a2-99e6-4492-8c3c-c338024fe53d.png">
- only the projects you deleted in the past 30 days can be restored with the extra permission of resourcemanager.projects.undelete
<img width="1567" alt="Screen Shot 2022-10-27 at 12 20 02 PM" src="https://user-images.githubusercontent.com/94715080/198344904-c49efdbe-abf9-4714-874b-dd2170fd247b.png">
- other projects we can restore with owner within the 30 day window
- <img width="1580" alt="Screen Shot 2022-10-27 at 12 24 23 PM" src="https://user-images.githubusercontent.com/94715080/198345829-b19953fe-b002-4dcf-9b24-0ede9e7b7804.png">
- Turn billing back on to any shared billing account and the project is ready again - we will go back up and formally delete the project now
<img width="1556" alt="Screen Shot 2022-10-27 at 12 27 14 PM" src="https://user-images.githubusercontent.com/94715080/198346406-f8bd0d5c-70c1-42e9-9970-1bacc028c10a.png">

## Residual Billing
- There may be a residual bill for essentially empty accounts - of 0.46 - investigating how to remove this charge
- <img width="417" alt="Screen Shot 2022-10-27 at 1 04 36 PM" src="https://user-images.githubusercontent.com/94715080/198353947-be2bc29e-5f00-4e6f-9f4c-4bf94536963a.png">
- in my case I have 2 projects that are billing under 0.01 per day with a cumulation of .23 and .21 = .44 - with 13% tax up to .49 - not all services are regional so if the buckets are in NA they will be taxed.  Anyway I will determine which resources are having resdidual - likely cloud storage bucket costs.
-   <img width="1688" alt="Screen Shot 2022-10-27 at 1 14 41 PM" src="https://user-images.githubusercontent.com/94715080/198355882-d569103c-df96-4e3f-afba-bab370a3b61a.png">

## Disabled Billing and Free Services
Note: Deleted projects are recoverable up to 30 days from "pending deletion" state - after that they are fully deleted from backup.   billing-disabled/unset projects stay in IAM and have active free resources (such as an IAM service account) | Manage Resources - and are visible in /billing/projects indefinitely (IE: I have non-empty billing disabled projects from 2014 in one of my orgs)
Therefore I recommend projects be in "Deleted" not "Disable Billing" state - unless you want to reenable them after 30 days.

For example an older billing disabled project

The project below has been in billing disabled state since 2014

<img width="1161" alt="Screen Shot 2022-11-08 at 14 46 18" src="https://user-images.githubusercontent.com/24765473/200663473-7ba824ce-33af-4ed9-8940-e4cc19ac3c4a.png">

I do however have a left over Google App Engine application (from an Eclipse in-IDE deployment) left over from 2019 that is created but not deployed - hence no billing account required yet.
<img width="1288" alt="Screen Shot 2022-11-08 at 14 48 54" src="https://user-images.githubusercontent.com/24765473/200663608-68813bb9-5698-4e80-b7f7-a7b9926f7405.png">

You can see that the service account created for GAE at 9AM on 2 May 2019
<img width="1193" alt="Screen Shot 2022-11-08 at 14 51 46" src="https://user-images.githubusercontent.com/24765473/200664086-573aa12e-17e1-483c-be17-860cc0027bb9.png">

<img width="981" alt="Screen Shot 2022-11-08 at 15 04 07" src="https://user-images.githubusercontent.com/24765473/200664110-7d8a32e1-93f1-45ac-8680-a7d0792e7afe.png">


# GCP Organization Deletion
This section details procedures around deleting one or more organizations.  The use case around org deletion is usually in the context of semi-automated sub-org creation/deletion as teams iterate in and out of project level GCP deployments in a multi-org multi-tenant landing zone structure.

Note:
- billing data is on a 24h refresh cycle

## References
- Deleting an organization resource [https://cloud.google.com/resource-manager/docs/creating-managing-organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization#deleting_an_organization_resource )
- Delete your organization's Google Account https://support.google.com/a/answer/9468554?hl=en
## Example Organization Deletion
There are two organizations involved in this use case - the org under deletion gcp...network and the org holding the billing id gcp...network.

We will need to delete the super admin reference to the org under deletion that may still may be associated as a billing account administrator on the organization holding the billing account this is step 2 in the "[creating-managing-organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization#deleting_an_organization_resource )" section

### Scenario 1: 
- historical billing - org still up - org BAA still associated (normal scenario)
- historical billing - org still up - org BAA unassociated more than 24h ago
- historical billing - org deleted more than 24h ago - org BAA still associated
- historical billing - org deleted more than 24h ago - org BAA unassociated more than 24h ago

Scenario: we will delete the organization gcp...network after at least 24h of billing association with the owning org approach...zone

#### 20230103:1000 org deletion started
Following https://cloud.google.com/resource-manager/docs/creating-managing-organization#deleting_an_organization_resource
- OA_ORG_D: Organization Administrator account (and Workspace super admin) - ad-s@gc*.g*.n*
- ORG_D: Organization to delete = gcp.*.network
- BID_1: Organization owning BID 1 = app*.gcp.z*
- BID_2: Organization owning BID 2 = gcp.z*

##### Current State
- The org admin OA_ORG_D for ORG_D is currently associated as a BAA under BID_1 and BID_2
- 

##### Actions
- delete 3 remaining projects including 2 stopped GCE VMs on ORG_D
- Note: billing should be disabled first - if not goto billing | account managment - disable billing on deleted projects
- dev-* with BID_1 app*
- gcloud-* with BID_2 gcp*
- (optionally disassociate OA_ORD_D from BID_1 and BID_2 - if you have BAA access to these other organizations
- verify no projects in billing | my projects
- verify single billing account directly under the org in billing
- verify 3 billing accounts under the org "none selected"
- delete all subscriptions except (cloud identity)
- follow https://support.google.com/a/answer/9468554?hl=en
- navigate to Account | Account settings | Account Management | Delete Account
- 
<img width="1515" alt="Screen Shot 2023-01-03 at 09 58 33" src="https://user-images.githubusercontent.com/24765473/210382631-bf14da36-255a-4e89-95b5-41f36e1d2cc4.png">

<img width="462" alt="Screen Shot 2023-01-03 at 10 05 02" src="https://user-images.githubusercontent.com/24765473/210383889-b481b578-b92c-40cf-b5f0-75b8202dab01.png">

Delete account

<img width="1502" alt="Screen Shot 2023-01-03 at 10 07 09" src="https://user-images.githubusercontent.com/24765473/210384278-cb3d85df-f625-426a-b016-e60136119f2b.png">

Check account

- attempting to login = "This account was recently deleted and may be recoverable. Click Next to attempt to restore this account."

##### Verify Deleted Account
- check shared billing at BID_1 and notice the BAA association now appends the following to the deleted account "**uid=5034....247802**"
- We will wait 24h to verify whether billing history stays up and also verify whether the BAA assocation deletion has an effect on billing history (deletes historical records) - by removing the BAA only from BAA_2
- To verify whether the GCP super admin gcloud/cloud-identity account has been deleted - check role associations in https://console.cloud.google.com in any other organization linked to the account and look for a ?uid=.... appended to the email
- Before
<img width="1264" alt="Screen Shot 2023-01-03 at 10 12 31" src="https://user-images.githubusercontent.com/24765473/210385313-989e6d57-5017-427e-b31e-50e7e0054c9e.png">
- After

##### Remove Billing ID association for one of the orgs
- on g*.z* removing billing association on a deleted project
- removing the BAA role on the deleted account
- in 24h check historical billing still shows for this deleted account

<img width="1729" alt="Screen Shot 2023-01-03 at 10 42 43" src="https://user-images.githubusercontent.com/24765473/210390987-a90391cb-08f5-4bac-a63a-898ad72a9ac6.png">

<img width="546" alt="Screen Shot 2023-01-03 at 10 43 05" src="https://user-images.githubusercontent.com/24765473/210391070-f90a30f5-077a-4ea8-adba-a848a455b672.png">

<img width="710" alt="Screen Shot 2023-01-03 at 10 44 25" src="https://user-images.githubusercontent.com/24765473/210391286-23682880-25ea-41b7-8459-98fca4ae5662.png">

delete principal for "Billing Account Administrator" role on the owning organization of one of the billing accounts.

<img width="403" alt="Screen Shot 2023-01-03 at 10 47 19" src="https://user-images.githubusercontent.com/24765473/210391797-9a144be4-3293-4411-9157-fd07596d47c6.png">

<img width="551" alt="Screen Shot 2023-01-03 at 10 48 00" src="https://user-images.githubusercontent.com/24765473/210391972-cc1fae4c-d347-47fd-b11b-77f9d668e086.png">

Principal "a...er@gc...rk?uid=503...47802" successfully removed from all policies on resource "billingAccounts/01...05.."

We still have historical billing data - will recheck after 24h
<img width="899" alt="Screen Shot 2023-01-03 at 10 49 34" src="https://user-images.githubusercontent.com/24765473/210392260-9cbeab6c-3997-4c8f-b194-a01a8a560c8e.png">


## Shared Billing considerations during Organization Deletion
In the shared billing account owning organization you will continue to see historical billing metrics around any projects, folders and the organization itself after deletion.

- see historical organization data under billing | Reports | 90 days
- specifically here gcp...services is historical but gcp...network is a currently billing project
 
<img width="1428" alt="Screen Shot 2022-12-23 at 8 00 35 AM" src="https://user-images.githubusercontent.com/94715080/209340296-db77824c-d95a-4f60-b31e-d32298125557.png">


- in the report view you will notice that we still show gcp...services org project traffic-os up to Dec 2 (it is Dec 23rd in this capture) - even though the org
<img width="1431" alt="Screen Shot 2022-12-23 at 8 05 05 AM" src="https://user-images.githubusercontent.com/94715080/209340949-b0b2a9e3-639f-41e1-ab59-b5ce874c3b49.png">

- in the report view note that a 3rd org landing...zone that had billing traffic in Nov under the fortigate project shows billing data even though the organization SA was removed from the billing account administrator role on the owning org approach...zone more than 24h ago.

<img width="1143" alt="Screen Shot 2022-12-23 at 8 51 06 AM" src="https://user-images.githubusercontent.com/94715080/209346766-b7f505a4-836d-460e-9b86-7eb7f5ed554b.png">

the landing...zone SA is not in the BAA list below

<img width="1129" alt="Screen Shot 2022-12-23 at 8 49 15 AM" src="https://user-images.githubusercontent.com/94715080/209346503-5b675585-ce2b-48e3-a791-3652aa0ff5ba.png">

# Multi-Organization

Multi organization single pane is possible (flat model) pending details....
<img width="1087" alt="Screen Shot 2023-04-13 at 11 51 59 AM" src="https://user-images.githubusercontent.com/94715080/231815565-86b2674a-730d-49fd-8cf9-9c61b3d8dd5d.png">

# GCP Resources
## Resource Manager
### Resource Manager Tags

- reference https://cloud.google.com/resource-manager/docs/tags/tags-creating-and-managing
- https://cloud.google.com/resource-manager/docs/tags/tags-overview?_gl=1*iyy0b4*_ga*NjE0MzMxMTI0LjE2Nzg5MTA2MTE.*_ga_WH2QY8WWF5*MTcxMDUyMzQzMS41My4xLjE3MTA1MjU0MzUuMC4wLjA.&_ga=2.52202094.-614331124.1678910611
- Issue https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/729

#### Query on Organization or Project level Resource Manager Tags at the GCE Instance level 
- last update 20240315
Tags can be created at the GCP Organization level or the project level - but not the folder level.


##### Setup for Tags
- Add a couple tags - one at the organization level and one at the project level
- currently no tags setup
<img width="1421" alt="Screenshot 2024-03-15 at 11 13 47" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/1967a6c1-7655-45c0-9696-68573fa6b90d">

##### Create Tag Key
```
michael@cloudshell:~$ gcloud config set project cuda-old
# create tag key
michael@cloudshell:~ (cuda-old)$ TAG_NAME=gpu
michael@cloudshell:~ (cuda-old)$ BOOT_PROJECT_ID=cuda-old
michael@cloudshell:~ (cuda-old)$ ORGANIZATION_ID=$(gcloud projects get-ancestors $BOOT_PROJECT_ID --format='get(id)' | tail -1)
michael@cloudshell:~ (cuda-old)$ SUPER_ADMIN_EMAIL=$(gcloud config list --format json|jq .core.account | sed 's/"//g')
michael@cloudshell:~ (cuda-old)$ gcloud organizations add-iam-policy-binding $ORGANIZATION_ID --member=user:$SUPER_ADMIN_EMAIL --role=roles/resourcemanager.tagAdmin --quiet > /dev/null 1>&1
Updated IAM policy for organization [583675367868].
michael@cloudshell:~ (cuda-old)$ gcloud organizations add-iam-policy-binding $ORGANIZATION_ID --member=user:$SUPER_ADMIN_EMAIL --role=roles/resourcemanager.tagUser --quiet > /dev/null 1>&1
Updated IAM policy for organization [583675367868].

michael@cloudshell:~ (cuda-old)$ TAG_NAME=gpu
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags keys create $TAG_NAME --parent=$RESOURCE_ID
Waiting for TagKey [gpu] to be created...done.                                                                                                  
createTime: '2024-03-15T15:21:45.515777Z'
etag: Xk0352M/9L4GEdKXgCZ9FQ==
name: tagKeys/281480420865053
namespacedName: 583675367868/gpu
parent: organizations/583675367868
shortName: gpu
updateTime: '2024-03-15T15:21:45.515777Z'
```
##### Get Tag Key
```
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags keys describe tagKeys/281480420865053
createTime: '2024-03-15T15:21:45.515777Z'
etag: Xk0352M/9L4GEdKXgCZ9FQ==
name: tagKeys/281480420865053
namespacedName: 583675367868/gpu
parent: organizations/583675367868
shortName: gpu
updateTime: '2024-03-15T15:21:45.515777Z'


```

##### Create Tag Value
```
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags values create L4x2  --parent=tagKeys/281480420865053
Waiting for TagValue [L4x2] to be created...done.                                                                                               
createTime: '2024-03-15T15:25:49.385598Z'
etag: vcOwj3mv2sVJl3simNyvFA==
name: tagValues/281477109412436
namespacedName: 583675367868/gpu/L4x2
parent: tagKeys/281480420865053
shortName: L4x2
updateTime: '2024-03-15T15:25:49.385598Z'

michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags values describe tagValues/281477109412436
createTime: '2024-03-15T15:25:49.385598Z'
etag: vcOwj3mv2sVJl3simNyvFA==
name: tagValues/281477109412436
namespacedName: 583675367868/gpu/L4x2
parent: tagKeys/281480420865053
shortName: L4x2
updateTime: '2024-03-15T15:25:49.385598Z'

```

##### Attach tag key/value to resource
- attaching directly to VM in this case

```
michael@cloudshell:~ (cuda-old)$ export TAG_RESOURCE_ID=//cloudresourcemanager.googleapis.com/projects/196717963363
michael@cloudshell:~ (cuda-old)$ export TAGVALUE_NAME=tagValues/281477109412436

list out tags on the org
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/$RESOURCE_ID
Listed 0 items.

list out tags on the project
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/cuda-old
Listed 0 items.

and inherited via --effective
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/cuda-old --effective
Listed 0 items.

list out existing tags on the instance

```

##### Bind Tags to an instance


https://cloud.google.com/compute/docs/tag-resources#adding_tags_to_a_resource
```
michael@cloudshell:~ (cuda-old)$ PROJECT_NUMBER=196717963363
michael@cloudshell:~ (cuda-old)$ ZONE=us-central1-a
michael@cloudshell:~ (cuda-old)$ VM_ID=3097255122501145313
michael@cloudshell:~ (cuda-old)$ REGION=us-central1
michael@cloudshell:~ (cuda-old)$ export TAGVALUE_NAME=tagValues/281477109412436

michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings create --tag-value=$TAGVALUE_NAME --parent=//compute.googleapis.com/projects/$PROJECT_NUMBER/zones/$ZONE/instances/$VM_ID --location us-central1-a
done: true
response:
  '@type': type.googleapis.com/google.cloud.resourcemanager.v3.TagBinding
  name: tagBindings/%2F%2Fcompute.googleapis.com%2Fprojects%2F196717963363%2Fzones%2Fus-central1-a%2Finstances%2F3097255122501145313/tagValues/281477109412436
  parent: //compute.googleapis.com/projects/196717963363/zones/us-central1-a/instances/3097255122501145313
  tagValue: tagValues/281477109412436
  tagValueNamespacedName: 583675367868/gpu/L4x2
```

<img width="1438" alt="Screenshot 2024-03-15 at 12 22 12" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/f31d8c3f-f40f-4aee-97e5-e49dc70081f4">

<img width="1414" alt="Screenshot 2024-03-15 at 12 26 01" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/1b03fc02-e35d-4037-a449-711d8f50480a">

##### Query Tags

```


michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list  --parent=//compute.googleapis.com/projects/$PROJECT_NUMBER/zones/$ZONE/instances/$VM_ID --location us-central1-a
---
name: tagBindings/%2F%2Fcompute.googleapis.com%2Fprojects%2F196717963363%2Fzones%2Fus-central1-a%2Finstances%2F3097255122501145313/tagValues/281477109412436
parent: //compute.googleapis.com/projects/196717963363/zones/us-central1-a/instances/3097255122501145313
tagValue: tagValues/281477109412436


# from Martin via the json spec for the API
https://cloud.google.com/compute/docs/reference/rest/v1/instances/get

michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --format='table(name,labels,params.resourceManagerTags,tags.list())'
NAME: instance-20240227-002215
LABELS: {'container-vm': 'cos-stable-109-17800-147-15', 'running': 'magellan'}
RESOURCE_MANAGER_TAGS: 
TAGS: fingerprint=42WmSpB8rSM=

NAME: nvidia-rtx-virtual-workstation-window-4-vm
LABELS: {'goog-dm': 'nvidia-rtx-virtual-workstation-window-4'}
RESOURCE_MANAGER_TAGS: 
TAGS: fingerprint=ozGpPKykoWo=,items=['nvidia-rtx-virtual-workstation-window-4-deployment']

no resource manager tags
```
```
false positive
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --filter='tags.items:(gpu)'
WARNING: --filter : operator evaluation is changing for consistency across Google APIs.  tags.items:gpu currently matches but will not match in the near future.  Run `gcloud topic filters` for details.
NAME: nvidia-rtx-virtual-workstation-w-8-4gpu-vm
ZONE: us-east4-a
MACHINE_TYPE: g2-standard-48
PREEMPTIBLE: 
INTERNAL_IP: 10.150.0.3
EXTERNAL_IP: 
STATUS: TERMINATED

```

https://cloud.google.com/sdk/gcloud/reference/topic/filters

```
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --filter="tags.items=tagKeys/281480420865053"
Listed 0 items.


```

##### Bind organization level tag to project
- this one already has a value
<img width="1375" alt="Screenshot 2024-03-15 at 13 24 07" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/34015637-a380-44e3-9082-95097d81d83d">

add a 2nd tag binding to the project and then list using --effective to get both the project and instance tag bindings
```
export TAGVALUE2_NAME=tagValues/281476455852818

michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings create --tag-value=$TAGVALUE2_NAME --parent=//cloudresourcemanager.googleapis.com/projects/$PROJECT_NUMBER
done: true
response:
  '@type': type.googleapis.com/google.cloud.resourcemanager.v3.TagBinding
  name: tagBindings/%2F%2Fcloudresourcemanager.googleapis.com%2Fprojects%2F196717963363/tagValues/281476455852818
  parent: //cloudresourcemanager.googleapis.com/projects/196717963363
  tagValue: tagValues/281476455852818
  tagValueNamespacedName: 583675367868/environment/development

michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/$PROJECT_NUMBER
---
name: tagBindings/%2F%2Fcloudresourcemanager.googleapis.com%2Fprojects%2F196717963363/tagValues/281476455852818
parent: //cloudresourcemanager.googleapis.com/projects/196717963363
tagValue: tagValues/281476455852818
```

Now query both tags
<img width="1406" alt="Screenshot 2024-03-15 at 13 29 39" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/14b7c12a-5f67-449d-9066-c60ccfcc1358">

start at the bottom with full raw JSON

```
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --format json | grep L4x2
michael@cloudshell:~ (cuda-old)$

nothing
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --format json --filter="name~'instance-20240227.*'" 
[
  {
    "canIpForward": false,
    "confidentialInstanceConfig": {
      "enableConfidentialCompute": false
    },
    "cpuPlatform": "Intel Broadwell",
    "creationTimestamp": "2024-02-26T16:25:51.662-08:00",

   "metadata": {
      "fingerprint": "C6Xzi4E0dRo=",
      "items": [
        {
          "key": "framework",
          "value": "NumPy/SciPy/scikit-learn"
        },
        {
          "key": "shutdown-script",
          "value": "/opt/deeplearning/bin/shutdown_script.sh"
        },
        {
          "key": "title",
          "value": "BASE.CUDA11.3.GPU"
        },
        {
          "key": "version",
          "value": "112"
        },
        {
          "key": "ssh-keys",


    "shieldedInstanceConfig": {
      "enableIntegrityMonitoring": true,
      "enableSecureBoot": false,
      "enableVtpm": true
    },
    "shieldedInstanceIntegrityPolicy": {
      "updateAutoLearnPolicy": true
    },
    "startRestricted": false,
    "status": "TERMINATED",
    "tags": {
      "fingerprint": "IBk9zLcW_is=",
      "items": [
        "deeplearning-vm",
        "http-server",
        "https-server"
      ]
    },
    "zone": "https://www.googleapis.com/compute/v1/projects/cuda-old/zones/europe-west4-a"
  }
]
```

##### Check tag value is on key bound to Instance:

Yes, already added key/value pair
<img width="874" alt="Screenshot 2024-03-15 at 13 48 24" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/a67850b7-cbc4-4169-80aa-5fdec4e2e426">
plus inherited tags from the org
<img width="1377" alt="Screenshot 2024-03-15 at 13 57 34" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/5c9a9bd5-cfe6-4d0e-8520-503cbb171837">


##### Triage json output for key/value on Instance

We know we have 2 tags that appear on the console for the instance in question
- environment:dev (organization binding)
- gpu:L4x2 (instance)

we directly query again and apply jq to the output
```
our instance id is 3097255122501145313

tags:
  fingerprint: 42WmSpB8rSM=
zone: https://www.googleapis.com/compute/v1/projects/cuda-old/zones/us-central1-a
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list  --filter="name~'instance-20240227-002215'"  --format="yaml" | grep tags
tags:

the tags attribute can be expanded and check params.resourceManagerTags

michael@cloudshell:~ (cuda-old)$ gcloud compute instances list  --filter="name~'instance-20240227-002215'"  --format="yaml(tags)"
---
tags:
  fingerprint: 42WmSpB8rSM=

no
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list  --filter="name~'instance-20240227-002215'"  --format="yaml(params.resourceManagerTag)"
---
  null

michael@cloudshell:~ (cuda-old)$ gcloud compute instances describe instance-20240227-002215 --zone us-central1-a --format="value(tags.items)" 
michael@cloudshell:~ (cuda-old)$ 

```

Checking API spec

https://cloud.google.com/compute/docs/reference/rest/v1/instances/list
```
     "disks": [
        {
          "kind": string,
 ...
          "initializeParams": {
...
            "labels": {
              string: string,
              ...
            },
            "sourceSnapshot": string,
            "architecture": enum,
            "resourceManagerTags": {
              string: string,
              ...
            },
            "provisionedThroughput": string,
            "enableConfidentialCompute": boolean,
            "storagePool": string
          },

   "params": {
        "resourceManagerTags": {
          string: string,
          ...
        }

empty

michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --filter="name~'instance-20240227-002215'" --format='table(params.resourceManagerTags)' 
RESOURCE_MANAGER_TAGS: 

```


of note there are regular instance tags via tags.list() but these are not the tags we want - we need bound params.resourceManagerTags
https://cloud.google.com/sdk/gcloud/reference/compute/instances/add-tags
```
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --format="table(name,status,tags.list())"
NAME: instance-20240227-002215
STATUS: RUNNING
TAGS: fingerprint=42WmSpB8rSM=

NAME: nvidia-rtx-virtual-workstation-window-4-vm
STATUS: TERMINATED
TAGS: fingerprint=ozGpPKykoWo=,items=['nvidia-rtx-virtual-workstation-window-4-deployment']
```

##### Resource Manager Tags on Instance via Describe
https://cloud.google.com/sdk/gcloud/reference/compute/instances/describe

```
michael@cloudshell:~ (cuda-old)$ gcloud compute instances describe instance-20240227-002215 --format='table(params.resourceManagerTags,tags.list())'  --zone=us-central1-a
RESOURCE_MANAGER_TAGS: 
TAGS: fingerprint=42WmSpB8rSM=
```

Checking
https://cloud.google.com/sdk/gcloud/reference/resource-manager/tags/values/describe

```
org level
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags keys list --parent=organizations/$ORGANIZATION_ID
NAME: tagKeys/281477004159305
SHORT_NAME: environment
DESCRIPTION: 

NAME: tagKeys/281480420865053
SHORT_NAME: gpu
DESCRIPTION: 

NAME: tagKeys/97997085260
SHORT_NAME: dev
DESCRIPTION: dev

project level inheritance only

```
There might be a problem with the same gpu tag/value on the org and the instance - adding a 2nd instance local tag
same key but different value required
https://cloud.google.com/resource-manager/docs/tags/tags-overview#inheritance

<img width="1407" alt="Screenshot 2024-03-15 at 17 23 50" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/46de6a44-05f1-4663-a08b-cf0b2d919a04">

##### Effective tag bindings - inheritance at the project level
```
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/cuda-old
---
name: tagBindings/%2F%2Fcloudresourcemanager.googleapis.com%2Fprojects%2F196717963363/tagValues/281476455852818
parent: //cloudresourcemanager.googleapis.com/projects/196717963363
tagValue: tagValues/281476455852818
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//cloudresourcemanager.googleapis.com/projects/cuda-old --effective 
---
namespacedTagKey: 583675367868/environment
namespacedTagValue: 583675367868/environment/development
tagKey: tagKeys/281477004159305
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281476455852818

```

##### Tags on the instance - including tag inheritance

```
michael@cloudshell:~ (cuda-old)$ PROJECT_NUMBER=196717963363
michael@cloudshell:~ (cuda-old)$ ZONE=us-central1-a
michael@cloudshell:~ (cuda-old)$ VM_ID=3097255122501145313
michael@cloudshell:~ (cuda-old)$ REGION=us-central1
michael@cloudshell:~ (cuda-old)$ gcloud resource-manager tags bindings list --parent=//compute.googleapis.com/projects/$PROJECT_NUMBER/zones/$ZONE/instances/$VM_ID --effective --location=$ZONE
---
namespacedTagKey: 583675367868/gpu
namespacedTagValue: 583675367868/gpu/L4x2
tagKey: tagKeys/281480420865053
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281477109412436
---
inherited: true
namespacedTagKey: 583675367868/environment
namespacedTagValue: 583675367868/environment/development
tagKey: tagKeys/281477004159305
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281476455852818
michael@cloudshell:~ (cuda-old)$ 
```

related is that with the --effective tag - I now see the same 2 tags on the instance in gcloud that I see in the console (local and inherited)

##### Query for tags on Instances list
I think we may need to pipe the instance ID's from a list in the gcloud resource-manager tags bindings list - command above

```
pipe following
michael@cloudshell:~ (cuda-old)$ gcloud compute instances list --format='value(id)' 
3097255122501145313
5839359129841279351
8557521086831079305
4671609422449681801
7354295323227830391
2110892445322145001
2522328781629512718
1582019458233620485
8722103262972774360
2076196582829647435
3188326017067447870
``` 

###### Script that lists instances in a region with their resource tags
update: use json

```

to run
michael@cloudshell:~ (cuda-old)$ gcloud config set project cuda-old
Updated property [core/project].
michael@cloudshell:~ (cuda-old)$ ./tags.sh


#!/bin/bash
export PROJECT_NUMBER=196717963363
export ZONE=us-central1-a
export X1=$(gcloud compute instances list --format='value(id)' --filter="zone~'${ZONE}'")
for i in $X1; do
  echo "Instance ID: $i"
  gcloud resource-manager tags bindings list --parent=//compute.googleapis.com/projects/$PROJECT_NUMBER/zones/$ZONE/instances/$i --effective --location=$ZONE 
done


michael@cloudshell:~ (cuda-old)$ ./tags.sh 
Instance ID: 3097255122501145313
---
namespacedTagKey: 583675367868/gpu
namespacedTagValue: 583675367868/gpu/L4x2
tagKey: tagKeys/281480420865053
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281477109412436
---
inherited: true
namespacedTagKey: 583675367868/environment
namespacedTagValue: 583675367868/environment/development
tagKey: tagKeys/281477004159305
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281476455852818
Instance ID: 5839359129841279351
---
inherited: true
namespacedTagKey: 583675367868/environment
namespacedTagValue: 583675367868/environment/development
tagKey: tagKeys/281477004159305
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281476455852818
Instance ID: 8557521086831079305
---
inherited: true
namespacedTagKey: 583675367868/environment
namespacedTagValue: 583675367868/environment/development
tagKey: tagKeys/281477004159305
tagKeyParentName: organizations/583675367868
tagValue: tagValues/281476455852818
```
