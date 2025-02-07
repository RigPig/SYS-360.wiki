- I downloaded the AWS CLI windows version [from their site](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

![image](https://github.com/user-attachments/assets/7a668d47-dced-40d7-ad64-5e1f7c2853ec)

- For CLI access via my home desktop to my AWS instance configured for this course, I need to put the API info in %USERPROFILE%\.aws\credentials

- Find the file and then put in the API info from screenshot 1

![image](https://github.com/user-attachments/assets/a0fb8afa-3c5b-4366-aa80-bd045e1e7f72)

## Creating an EC2 instance via CLI

- We run a command and specify all of the info needed to start an instance. Lets compare this with the GUI just for reference

![image](https://github.com/user-attachments/assets/b94f5ea6-9cc8-4a1e-ab00-cacc40d97e7e)

![image](https://github.com/user-attachments/assets/4cb42698-8c1d-4400-bf88-5a5d02757fb8)

- The CLI output lists all the relevant information. We can cross check with the console:

![image](https://github.com/user-attachments/assets/ed6f78f6-e09e-4799-a40a-732deb3c40f5)

![image](https://github.com/user-attachments/assets/92ebeafa-4afe-4fc8-b93f-afdefea9611e)

## SSH

We can SSH into our newly created instance

![image](https://github.com/user-attachments/assets/0958cf8b-8650-4195-84b8-88a44a77fc7b)

- Make sure the security group allows for SSH
- Make sure you have access to the key file from configuration
- Make sure you know the user

We can exit SSH and shutdown via the command line

![image](https://github.com/user-attachments/assets/92c0a5b0-d399-4e63-b6f9-4ce304aa1a4b)


## Problems

- I created my first instance via the CLI of an ubuntu instance. I was unable to ssh because I didn't have the .pem file anymore so I created a new key pair and launched a new instance of amazon linux.


