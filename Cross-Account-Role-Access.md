## Create Cross-Account Role to grant ADT Access to your S3 Bucket
1. Download the [CloudFormation Template](https://github.com/bosch-engineering/automotive_data_transformer_support/blob/main/cross_account_role.json) for the cross-account role.

2. Create a new CloudFormation Stack in AWS CloudFormation Service:

![image](https://github.com/bosch-engineering/automotive_data_transformer_support/assets/91074947/15dde2e8-b4bf-45d6-a2dc-cdc533db700d)

3. Fill the form for creating the stack:

![image](https://github.com/bosch-engineering/automotive_data_transformer_support/assets/54136241/b2595595-1c79-4c4c-84d3-e3d32163b72d)

* You can find the external ID and the ADT account ID (MasterAccountName) in the onboarding email.

4. Build the stack.

## About the Cross Account Role Access
For better understanding this process, please read about the cross account role access: <br>
https://aws.amazon.com/blogs/apn/securely-accessing-customer-aws-accounts-with-cross-account-iam-roles/<br>
https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html<br>
https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html