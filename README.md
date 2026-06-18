<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Encrypt Data with AWS KMS

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-kms)

**Author:** Abhishek Iyer  
**Email:** aiyer084@gmail.com

---

![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_w0x1y2z3)

---

## Introducing Today's Project!

In this project, I will demonstrate how to protect sensitive data in AWS using AWS Key Management Service (KMS). We will create and manage encryption keys, use those keys to encrypt an Amazon DynamoDB database, test data encryption and decryption, observe how AWS blocks unauthorized access, and configure permissions so authorized users can securely access encrypted data.

### Tools and concepts

Services I used include AWS Key Management Service (KMS), Amazon DynamoDB, and AWS Identity and Access Management (IAM).

Key concepts I learned include encryption, encryption keys, key policies, access control, IAM permissions, data protection, and transparent data encryption.

### Project reflection

This project took me approximately 1 hour to complete. The most challenging part was understanding how KMS key policies interact with IAM permissions and how encryption affects access to data. It was most rewarding to see how AWS automatically protects encrypted data and denies unauthorized access.

I chose to do this project today because data security is a critical aspect of cloud computing and cybersecurity. Learning how encryption works in AWS helps me build practical cloud security skills. Something that would make learning with NextWork even better is having more real-world security scenarios and troubleshooting exercises.

---

## Encryption and KMS

Encryption is the process of converting readable data into an unreadable format so that only authorized users can access it. Companies and developers use encryption to protect sensitive information such as customer records, financial data, and confidential business information.

Encryption keys are digital codes used to encrypt and decrypt data.



AWS KMS is a managed service that enables users to create, manage, and control cryptographic keys. Key management systems are important because they centralize key storage, improve security, and simplify encryption management.

Encryption keys are broadly categorized as symmetric and asymmetric keys. I set up a symmetric key because it is commonly used for encrypting data stored in AWS services and provides efficient encryption and decryption.

![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_a2b3c4d5)

---

## Encrypting Data

My encryption key safeguards data in DynamoDB, which is a fully managed NoSQL database service provided by AWS. DynamoDB stores data in tables and is designed for high performance, scalability, and reliability.

I configured DynamoDB to use my KMS key for server-side encryption, ensuring that all data stored in the table is protected at rest.



![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_q8r9s0t1)

---

## Data Visibility

Rather than controlling who has access to the key directly, KMS manages user permissions through key policies and IAM policies.

Despite encrypting my DynamoDB table, I could still see the table's items because I had the necessary permissions to use the encryption key. DynamoDB uses transparent data encryption, which means encryption and decryption happen automatically in the background without requiring manual intervention from users or applications.

![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_c0d1e2f3)

---

## Denying Access

I configured a new IAM user to test access restrictions on encrypted data. The permission policies I granted this user allowed access to DynamoDB resources but did not allow access to the KMS encryption key.

After accessing the DynamoDB table as the test user, I encountered an access denied error because the user lacked permission to use the KMS key. This confirmed that encrypted data cannot be accessed without the appropriate key permissions, even if database permissions are granted.

![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_w0x1y2z3)

---

## EXTRA: Granting Access

To let my test user use the encryption key, I updated the KMS key policy and granted the user permission to perform cryptographic operations with the key.

My key's policy was updated to allow the test user to use the key for encryption and decryption operations.

Using the test user, I retried accessing the DynamoDB table. I observed that the user could now successfully view and interact with the encrypted data, which confirmed that access to encrypted resources depends on both resource permissions and KMS key permissions.

Encryption secures data instead of controlling resource access directly. I could combine encryption with IAM access controls and least-privilege permissions to create a stronger security model that protects sensitive information from unauthorized users.

![Image](http://learn.nextwork.org/enthusiastic_navy_agile_cape_gooseberry/uploads/aws-security-kms_feffb2fb8)

---

---
