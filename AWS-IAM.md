# Manage who can access AWS services and what actions they can perform on those services

> The IAM dashboard in AWS
![image](https://github.com/user-attachments/assets/190fd1dc-f024-48a8-8e05-812feede8213)

> Permissions of a user group
![image](https://github.com/user-attachments/assets/a90a2446-328e-4c37-ab35-8a87249bea4f)

-Managed Policies are pre-built policies (built either by AWS or by your administrators) that can be attached to IAM Users and Groups

##  Structure of the statements in an IAM Policy

![image](https://github.com/user-attachments/assets/e91b703a-8ba3-4e8d-a73d-8f6fb69a619d)

- **Effect** says whether to Allow or Deny the permissions.

-**Action** specifies the API calls that can be made against an AWS Service (eg cloudwatch:ListMetrics).

-**Resource** defines the scope of entities covered by the policy rule (eg a specific Amazon S3 bucket or Amazon EC2 instance, or * which means any resource).

- The **EC2-Admin** group has an **inline policy**, a policy that can be assigned to one user or group.
![image](https://github.com/user-attachments/assets/33349c2c-8670-44e5-84a0-68b42e203fa1)
