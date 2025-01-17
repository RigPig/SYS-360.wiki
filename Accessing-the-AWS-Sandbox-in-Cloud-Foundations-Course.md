# Access the sandbox environment: 

![{C82A2A54-ABBD-4CAB-AD84-B89911BF6761}](https://github.com/user-attachments/assets/ec00ce64-3d4e-4ef5-bbde-bb6160ee5bc5)

## AWS Management Console 

![image](https://github.com/user-attachments/assets/eae77b50-5608-49ea-9344-7e239ae478ef)
note the preconfigured credentials 

output from " aws sts get-caller-identity" from terminal
![{63F699E4-222D-495E-92CF-15F6D71F7D2D}](https://github.com/user-attachments/assets/520440c5-e8a3-411d-a2c1-d2002bdd3d9b)
 
I'm starting off by launching a simple amazon linux instance 

![image](https://github.com/user-attachments/assets/1b02b202-5c3c-4b3a-9b8c-16299bcd6002)
![{8DF5704E-A119-4BE8-9F3D-698E385447EE}](https://github.com/user-attachments/assets/a7a43cc7-c138-44d0-a028-df373d60ad55)

## SSHing into the instance from a different device
- Different users need to be able to access instances, but they shouldn't go through the management console to do it. They would SSH into it.
1. Download the .pem key file from the lab environment
2. Open powershell on my main device 
`ssh -i <filename>.pem ec2-user@<public-ip-address>`

![{2448AD24-05F6-4CEA-83E7-F11E68D0FF5C}](https://github.com/user-attachments/assets/bbea5831-894b-4335-8798-a2dbdf32e4ef)



