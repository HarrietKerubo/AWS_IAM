# Cloud Security with AWS IAM
### Project overview

In this project, I will demonstrate how to control access to AWS resources using IAM policies and user groups

### Tools and concepts

The services I used were EC2 and IAM.

Key concepts include:

- Creating an EC2 instance
- Creating an IAM policy using JSON
- Creating IAM groups and attaching a policy to a group
- Creating IAM users and adding them to a group.

I created an EC2 instance for production

During creation,I added an production environment tag to help identify the instance.

![Image](http://learn.nextwork.org/calm_chartreuse_playful_saci_perere/uploads/aws-security-iam_2e0e5a5d)

The Env tag will enable us to attach all instances related to this tag,to a particular policy. Tags are good for managing a group of resources (e.g for cost allocation and attaching policies)

I then created the second instance for the development environment

<img width="1912" height="418" alt="image" src="https://github.com/user-attachments/assets/b827f73a-195f-4c39-9f7c-de0dd4c48f3b" />

<img width="1287" height="490" alt="image" src="https://github.com/user-attachments/assets/70343f76-6438-43e1-949c-ca31695f8dcb" />

## IAM Policy

Next, I created an IAM policy to give the intern access to the development environment

IAM Policies are are rules defining who can do what with your AWS resources

The policy allows all actions on all resources with the Env-development tag and explicitly denies creation and deletion of tags
Deny effect always takes precedence over allow 


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{    
  "Version": "2012-10-17",    
  "Statement": [        
    {            
      "Effect": "Allow",            
      "Action": "ec2:*",            
      "Resource": "*",            
      "Condition": {                
        "StringEquals": {                    
          "ec2:ResourceTag/Env": "development"                
        }            
      }        
    },        
    {            
      "Effect": "Allow",            
      "Action": "ec2:Describe*",            
      "Resource": "*"        
    },        
    {            
      "Effect": "Deny",            
      "Action": [                
        "ec2:DeleteTags",                
        "ec2:CreateTags"            
      ],            
      "Resource": "*"        
    }    
  ] 
}

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


Since I created the policy myself, it is a customer-managed policy

 <img width="1471" height="469" alt="image" src="https://github.com/user-attachments/assets/a55779c5-478c-4a5a-a136-96715f5ab47d" />


Next, I needed to enable the new intern to log in to the AWS account and access the relevant resources.

First, I created an Account Alias to make it easier to navigate to the login page (The account Alias replaces my account ID on the login URL, making it easy to read)

<img width="430" height="393" alt="image" src="https://github.com/user-attachments/assets/2884399c-38f9-4cc9-b768-ec7c1055cf9e" />


I then set up an IAM group and attached the policy I created earlier to the group. This means that every user added to this group will be subjected to the policy.

<img width="1869" height="384" alt="image" src="https://github.com/user-attachments/assets/7c23731b-02ce-41c1-9420-03660bf184fb" />

<img width="1311" height="624" alt="image" src="https://github.com/user-attachments/assets/ef155145-1f0b-4b5d-a679-ca101b4c5573" />

Next, I created the new user and added them to the group.

<img width="1448" height="724" alt="image" src="https://github.com/user-attachments/assets/8b65641a-3f55-49bc-92a5-fb3cb5159370" />

We now have the intern user, who is subjected to 1 policy which is attached via the group I created earlier

<img width="1649" height="362" alt="image" src="https://github.com/user-attachments/assets/76241cee-992e-47d1-b41e-5c05ceaec53d" />

## Testing the IAM Policies

Next, I logged in to AWS using the intern's access credentials to test if the IAM policy was applied correctly, limiting their access to development instance only

<img width="497" height="613" alt="image" src="https://github.com/user-attachments/assets/b9ef941e-9a5e-430a-b229-0973a0324896" />

Once I logged in as the new IAM user, I noticed that access to the Application dashboard was denied. This was because the user did not have permissions to list applications

<img width="734" height="537" alt="image" src="https://github.com/user-attachments/assets/ba11dd7a-8da8-456b-970f-7af1c516fa2f" />

The intern can see the launched EC2 instances but some permissions should be limited. 

<img width="1906" height="507" alt="image" src="https://github.com/user-attachments/assets/db5309af-0ce0-4f88-bb78-c2880952fd89" />

I checked to see if the user can take any action on the production instance:

<img width="1431" height="389" alt="image" src="https://github.com/user-attachments/assets/303d1317-1cb6-47f8-bc0b-0a7792625550" />

When I tried to stop the production instance there was an error. This was because the intern had no permission to take any action on the production instance

I then attempted to stop the dev instance and it was successful because the policy allows the user to take any action on the development instance

<img width="1872" height="87" alt="image" src="https://github.com/user-attachments/assets/064736a4-42f7-482a-8802-206d990d75e7" />

<img width="1828" height="371" alt="image" src="https://github.com/user-attachments/assets/9cdb5ca7-5358-4faf-8640-f40f84c46c39" />

### Conclusion

IAM is the backbone of secure cloud environments. It decides who can touch what, and under which conditions. Getting it right protects sensitive systems, prevents accidental damage, and keeps every action traceable. This project showed how clear policies, the right groups, and tested permissions can shape a safe and controlled AWS setup that supports both people and the business.
	
