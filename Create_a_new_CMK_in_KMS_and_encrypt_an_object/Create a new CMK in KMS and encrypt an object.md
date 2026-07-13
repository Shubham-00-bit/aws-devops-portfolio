# SEC01-AWS200 — Create a new CMK in KMS and Encrypt an Object

## 📌 Objective

Create a Customer Master Key (CMK) using AWS Key Management Service (KMS) and use it to encrypt an object uploaded to Amazon S3, ensuring encryption at rest with independent, key-level access control.

## 🧩 Architecture Overview

```
IAM User (Admin) ──► Creates CMK in KMS ──► Key Policy defines Admin + Usage permissions
                                                  │
                                                  ▼
                        Object Upload to S3 (SSE-KMS, referencing CMK ARN)
                                                  │
                                                  ▼
                        S3 calls KMS to encrypt/decrypt using the CMK
                                                  │
                       ┌──────────────────────────┴──────────────────────────┐
                       ▼                                                     ▼
        Authorized IAM User (has kms:Decrypt)              Unauthorized IAM User (no kms:Decrypt)
                       │                                                     │
                       ▼                                                     ▼
              Successfully downloads object                      AccessDenied on kms:Decrypt
                                                                (even with full S3 permissions)
```

## ☁️ Services Used

- **AWS Key Management Service (KMS)** — CMK creation and key policy management
- **Amazon S3** — object storage and server-side encryption (SSE-KMS)
- **AWS IAM** — user creation, permission scoping, and access control testing

## 🛠️ Steps Performed

### 1. Created a Customer Managed Key (CMK) in KMS
- Key type: Symmetric
- Key usage: Encrypt and decrypt
- Alias: `s3-object-encryption-key`
- Defined key administrator and key usage permissions restricted to a specific IAM user

### 2. Created an S3 Bucket
- Bucket: `shubham-kms-encryption-demo`
- Region: `us-east-2`

### 3. Uploaded an Object with SSE-KMS Encryption
- Selected **"Specify an encryption key"** → **"Override bucket settings for default encryption"**
- Encryption type: **Server-side encryption with AWS Key Management Service keys (SSE-KMS)**
- Selected the custom CMK (`s3-object-encryption-key`) instead of the default AWS-managed key (`aws/s3`)

### 4. Verified Encryption
- Confirmed via object **Properties → Server-side encryption settings** that the object was encrypted using the custom CMK's ARN (not the default `aws/s3` key)

### 5. Tested Access Control (Independent Key-Level Authorization)
- Created a second IAM user (`Test`) with **full S3 permissions** but **no KMS usage permissions** on the CMK
- Attempted to download the encrypted object as the `Test` user
- Result: request was denied — **not** due to S3 permissions, but specifically due to missing `kms:Decrypt` rights on the CMK

## ✅ Verification — Access Denied Proof

```xml
<Error>
  <Code>AccessDenied</Code>
  <Message>
    User: arn:aws:iam::471599727997:user/Test is not authorized to perform: kms:Decrypt
    on resource: arn:aws:kms:us-east-2:471599727997:key/b4761982-ab86-4674-bdcf-2de2d5706168
    because no identity-based policy allows the kms:Decrypt action
  </Message>
</Error>
```

This confirms the core concept of the project: **encryption access control via KMS operates as an independent layer on top of S3 permissions.** A user with full S3 read access still cannot read the object's contents without explicit `kms:Decrypt` authorization on the specific CMK used to encrypt it.

## 📚 Key Learnings

- **CMK vs AWS-managed key:** Customer-managed keys allow full control over key policies, rotation, and access — unlike the default `aws/s3` key which offers no custom access restrictions.
- **Layered access control:** S3 bucket/object permissions and KMS key permissions are evaluated independently. Both must allow the action for it to succeed.
- **Principle of least privilege:** Scoping key usage permissions to only the users/roles that need them prevents unauthorized decryption, even if broader storage-level access is granted elsewhere.
- **Auditability:** All KMS encrypt/decrypt calls (including denied attempts) are logged via CloudTrail, giving visibility into who is accessing sensitive data and when.

## 🖼️ Screenshots

1. KMS Key details (Key ID, ARN, status)
2. KMS Key policy (admin + usage permissions)
3. S3 object Properties showing SSE-KMS with custom CMK ARN
4. IAM Test user permissions (S3 access, no KMS access)
5. Access Denied error on `kms:Decrypt` attempt

---

*Part of the [AWS Projects Portfolio](https://github.com/shubhammurti/AWS-Projects-Portfolio) — Level 200*
