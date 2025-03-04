
![image](https://github.com/user-attachments/assets/087801df-65ab-459c-b3ff-7b7ec707645a)


# Creating a Security Group for the RDS DB Instance

![image](https://github.com/user-attachments/assets/492e8322-d929-41b3-9396-d1a40ded15bf)

![image](https://github.com/user-attachments/assets/87e30a27-98c5-4e91-b47d-08647b69403f)

- This configures the Database security group to permit inbound traffic on port 3306 from any EC2 instance that is associated with the Web Security Group.

# Create a DB Subnet Group

- This is used to tell RDS which subnets can be used for the database. Each DB subnet group requires subnets in at least two Availability Zones.

![image](https://github.com/user-attachments/assets/988e15c0-fcdd-493d-8fd3-0a5818241370)

- Note the subnets 

![image](https://github.com/user-attachments/assets/99ad822a-d043-416f-b610-a9e66dc52920)

# Create an Amazon RDS DB Instance

![image](https://github.com/user-attachments/assets/c9e87743-8d8a-47dc-b3be-de700c53ba60)

- Note the different types of deployments

![image](https://github.com/user-attachments/assets/fbd1c35a-6e26-4efd-8a5e-4d1f6e1f187d)

![image](https://github.com/user-attachments/assets/ea485931-f94a-48dd-84d6-ed44c3c2e505)

- My chosen deployment

![image](https://github.com/user-attachments/assets/d8ff6cca-d530-4dc4-b0ff-1f1c7e8b4781)

# Interact with Your Database

- IP given to me by the AWS Lab

![image](https://github.com/user-attachments/assets/0ac6951e-3ee5-4883-adca-084a9f4942e3)

- Configure endpoint from when I created the DB

![image](https://github.com/user-attachments/assets/079c66c0-2b2f-494b-b454-d5742a4dc33e)

- The DB is tied to a webserver given to me by the lab. 

***

