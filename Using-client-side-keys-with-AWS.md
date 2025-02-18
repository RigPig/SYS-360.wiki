# Key generation

- Download openssl

- In a cmd prompt, CD to its \ssl\bin directory

- Generate key

![image](https://github.com/user-attachments/assets/0d5b1190-c8e3-465c-af93-21dfa895413b)

# Uploading a file to S3 Bucket

In this example, I upload a file (me.jpg) to an Amazon S3 bucket (kevin-s3-demo-bucket) with Server-Side Encryption using a Customer-Provided Key (SSE-C).

![image](https://github.com/user-attachments/assets/cffc2e1e-03fd-4abd-9959-e0a8102a3488)

# Downloading a file from my S3 bucket

![image](https://github.com/user-attachments/assets/86457c1b-58dc-4ce0-82b6-0486162682df)

- I don't need to provide a key, because when I uploaded this file, "KevinBotsarisResume.docx" I did it with a key pair on AWS's side of things 