# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name: PHOLL CHANPHAYUK**
- **Student ID: e20220554**
- **Learner Lab user name: PHOLL_CHANPHAYUK**
- **Bucket name: my-bucket-575260337749**
- **Date completed: 11-12-2026**

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

i uploaded ayukine.jpg and the function created jpg folder and then i uploaded kvlogo.png and the function created png folder

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.  

file is uploaded to Amazon S3 with PUT request, S3 trigger sends a PUT event to AWS Lambda and it run the function with IAM role LabRole, the function copied the file into folder by its extension. then its print output is sent to Amazon Cloudwatch Logs.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?  

PUT event is trigger when an object is uploaded into the bucket so when we upload into the project, when function trigger and it trigger COPY event which is also a object create event, so if we use object create events, it would keep triggering the function.  

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

It needs permissions:
- S3 access to read, copy, delete and list objects in the bucket.
- CloudWatch Logs access to write the function's logs.  

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

AWS runs and manages the servers. Lambda is serverless. I pay only for the number of invocations and the compute time used, and nothing while the function is idle.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.