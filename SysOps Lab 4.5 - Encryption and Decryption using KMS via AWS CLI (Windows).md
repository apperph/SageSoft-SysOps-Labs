## Overview:
This activity will demonstrate how to encrypt and decrypt data using AWS KMS via the AWS CLI on a Windows machine.

## Prerequisites:

A Windows environment with AWS CLI installed and configured with appropriate credentials.

Permissions to create and manage KMS keys in your AWS account.

The OpenSSL utility installed on your Windows machine. You can download a binary distribution for Windows from a reliable source like the OpenSSL website or a third-party distributor.

### 1. Create KMS Customer Managed Key (CMK)
#### 1-a. Create a CMK

Run the following PowerShell command to create a Customer Managed Key (CMK) in AWS KMS:

```bash
aws kms create-key --description "apper-demo" --region ap-southeast-1
Note: The output of this command contains the KeyId you'll need later.
```
#### 1-b. Create an Alias for the CMK

To make the CMK easier to reference, create an alias. Replace <key-id-here> with the KeyId from the previous step.

```bash
aws kms create-alias --target-key-id <key-id-here> --alias-name "alias/apper-demo" --region ap-southeast-1
```

#### 1-c. Verify the Alias

Navigate to the AWS KMS console to confirm that the alias (alias/apper-demo) is associated with the new CMK.

### 2. Generate a Data Key
#### 2-a. Generate a Data Key

Run this PowerShell command to generate a data key using your CMK:

```bash
aws kms generate-data-key --key-id alias/apper-demo --key-spec AES_256 --region ap-southeast-1
```

The response will include:

Plaintext: The unencrypted data key (base64-encoded).
CiphertextBlob: The encrypted data key (base64-encoded).
KeyId: The ID of the CMK.
Important: The Plaintext value is only shown once. Do not close your terminal until you have saved it.

#### 2-b. Store the CiphertextBlob

Save the CiphertextBlob to a file. Replace <ciphertext-blob> with the value from the previous step.

```bash
"$(<ciphertext-blob>)" | Out-File -FilePath datakey_ciphertext_base64.txt -Encoding ascii
```

#### 2-c. Store the Plaintext

Save the Plaintext to a file. Replace <plaintext> with the value from step 2-a.

```bash
"$(<plaintext>)" | Out-File -FilePath datakey_plaintext_base64.txt -Encoding ascii
```

### 3. Decode the Plaintext
#### 3-a. Decode the Plaintext

We need to decode the base64-encoded plaintext key. On Windows, we'll use certutil.

```bash
certutil -decode datakey_plaintext_base64.txt datakey_plaintext_decoded.txt
```

This creates a file named datakey_plaintext_decoded.txt containing the raw, decoded plaintext key.

### 4. Encrypt a Text File
#### 4-a. Encrypt a Message

First, create a new text file named message.txt with the secret message: "This is a confidential message and should be encrypted".

Next, use OpenSSL to encrypt the message file with the decoded plaintext key. We'll use the -pass file: option to read the key directly from our decoded file.

```bash
openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -pass file:./datakey_plaintext_decoded.txt -in message.txt -out secret_message.txt
```

This creates secret_message.txt, which contains the encrypted data.

### 5. Delete Plaintext Files
#### 5-a. Remove Plaintext Files

For security, delete the plaintext files you no longer need.

```bash
Remove-Item datakey_plaintext_base64.txt, datakey_plaintext_decoded.txt, message.txt
```

### 6. Retrieve the Plaintext
#### 6-a. Decode the Ciphertext

Decode the base64-encoded ciphertext blob from the file created in step 2-b.

```bash
certutil -decode datakey_ciphertext_base64.txt datakey_ciphertext_decoded.txt
```

This creates datakey_ciphertext_decoded.txt containing the decoded ciphertext.

#### 6-b. Decrypt the Data Key

Retrieve the plaintext key by decrypting the ciphertext with the CMK.

```bash
aws kms decrypt --ciphertext-blob fileb://datakey_ciphertext_decoded.txt --region ap-southeast-1
```

The output will again contain the Plaintext key.

#### 6-c. Store and Decode the Retrieved Plaintext

Repeat steps 2-c and 3-a to store and decode the plaintext you just retrieved:

Save the Plaintext from the previous step to a new file.

```bash
"$(<plaintext-from-decrypt>)" | Out-File -FilePath datakey_plaintext_base64.txt -Encoding ascii
```

Decode it using certutil.

```bash
certutil -decode datakey_plaintext_base64.txt datakey_plaintext_decoded.txt
```

### 7. Decrypt the Secret Message
#### 7-a. Decrypt the Message

Decrypt the encrypted message file using the decoded plaintext key.

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -pass file:./datakey_plaintext_decoded.txt -in secret_message.txt
```

This command will output the original message: "This is a confidential message and should be encrypted".

### 8. Clean Up
#### 8-a. Schedule CMK Deletion

To clean up your AWS resources, schedule the CMK for deletion. Replace <key-id-here> with your CMK's KeyId.

```bash
aws kms schedule-key-deletion --key-id <key-id-here> --pending-window-in-days 7 --region ap-southeast-1
```

#### 8-b. Delete the Alias

Before the key can be deleted, remove its alias.

```bash
aws kms delete-alias --alias-name alias/apper-demo --region ap-southeast-1
```
