# Lab 5.2a – Serverless Computing

# Part A - Host a Static Website on S3

## Task 1: Create a bucket for your website

<img width="904" height="651" alt="image" src="https://github.com/user-attachments/assets/3b0f267f-9a84-4ea9-9c89-c454e731a9bb" />

Had to change the bucket name to `js-static-website-bucket` has to be lower case.

<img width="924" height="664" alt="image" src="https://github.com/user-attachments/assets/8893ee62-7090-4c89-994e-b587dc1c2341" />

The main thing which was changed was allowing for public access.

## Task 2: Create and upload three files

<img width="927" height="293" alt="image" src="https://github.com/user-attachments/assets/9028473d-5cc1-44e8-9d9f-ad05254095ed" />

Uploaded files from teams

## Task 3: Turn the bucket into a website

<img width="928" height="794" alt="image" src="https://github.com/user-attachments/assets/6be3ad99-09cd-4837-ba11-a6d12a8d6f30" />

<img width="950" height="308" alt="image" src="https://github.com/user-attachments/assets/914e25b3-ac5f-4771-ac94-656d1f541cf2" />

Got the expected 403 error.

## Task 4: Attach a bucket policy granting public read

<img width="927" height="686" alt="image" src="https://github.com/user-attachments/assets/1726b564-adcb-4b56-b35e-d984b642cf8a" />

<img width="959" height="314" alt="image" src="https://github.com/user-attachments/assets/f556ec2d-2696-4c9f-be64-8b20dea545fc" />

Website now able to be rendered

## Reflection — Record in Your Lab Notes

1. **You published a website with no server.**  
   Hosting a website with S3 requires much less configuration and maintenance than running Apache on an EC2 instance. With Apache, you need to configure and maintain the server, install and update Apache, manage security and firewall rules, and potentially configure networking such as ports and DNS. With S3 static hosting, AWS handles the underlying server infrastructure, so there is much less operational work.

2. **Your policy grants `s3:GetObject`.**  
   If the policy also granted `s3:PutObject` to `"*"`, anyone on the internet could upload objects to the S3 bucket. This could allow attackers to replace or add website files, potentially changing the content of the website or uploading malicious files.

3. **Static hosting cannot run server-side code.**  
   Two features that would require Lambda or an EC2 instance are user login/authentication and processing a contact form. These features require server-side code to process user input and perform actions that S3 cannot do by itself.

# Part B – Your First Lambda Function

## Task 5: Build hello-lambda

<img width="933" height="794" alt="image" src="https://github.com/user-attachments/assets/4a3eab14-e319-4a87-a129-5a55c90e4f13" />

<img width="919" height="107" alt="image" src="https://github.com/user-attachments/assets/b8831dcb-e2be-4580-98d4-1622b757cecd" />

It receives some data, prints three values from it, and then returns the first value.

## Task 6: Inspect and edit the code

<img width="641" height="318" alt="image" src="https://github.com/user-attachments/assets/71dc823a-0b1f-4e00-b320-e00e13c158e2" />

Uncommented code

<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/c5c5e329-a051-4f76-a99f-9d91e14507e7" />

Deployed

## Task 7: Create a test event and run it

<img width="308" height="671" alt="image" src="https://github.com/user-attachments/assets/d1845fed-13bb-4532-93f4-09a441d7d497" />

Created test event

```
tatus: Succeeded
Test Event Name: test11

Response:
"value1"

The area below shows the last 4 KB of the execution log.

Function Logs:
START RequestId: 237217a2-2cf5-4bf2-933f-58b4c2d870e6 Version: $LATEST
2026-08-19T22:55:51.913Z	237217a2-2cf5-4bf2-933f-58b4c2d870e6	INFO	Received event: {
  "key1": "value1",
  "key2": "value2",
  "key3": "value3"
}
2026-08-19T22:55:51.913Z	237217a2-2cf5-4bf2-933f-58b4c2d870e6	INFO	value1 = value1
2026-08-19T22:55:51.913Z	237217a2-2cf5-4bf2-933f-58b4c2d870e6	INFO	value2 = value2
2026-08-19T22:55:51.913Z	237217a2-2cf5-4bf2-933f-58b4c2d870e6	INFO	value3 = value3
END RequestId: 237217a2-2cf5-4bf2-933f-58b4c2d870e6
REPORT RequestId: 237217a2-2cf5-4bf2-933f-58b4c2d870e6	Duration: 1.97 ms	Billed Duration: 2 ms	Memory Size: 128 MB	Max Memory Used: 76 MB

Request ID: 237217a2-2cf5-4bf2-933f-58b4c2d870e6
```
Test was ran

# Reflection 

## Q1. What does this test actually do?

The test sends a JSON event containing `key1`, `key2`, and `key3` to the Lambda function. The JSON test event is used as the `event` parameter. The function prints the three values and returns the value of `key1`.

## Q2. Explain the Execution Result

- **Response:** The function returns `"value1"` because `return event.key1` returns the value of `key1`.

- **Function Logs:** The logs show the JSON event that was received, followed by the values of `key1`, `key2`, and `key3` that were printed by the function.

- **Duration vs Billed Duration:** The function took **1.97 ms** to run, but AWS billed it for **2 ms**, because Lambda billing uses rounded time intervals.

- **Memory Size vs Max Memory Used:** The function was configured with **128 MB** of memory but only used **76 MB**. This shows the function did not need all of the available memory.

- **Request ID:** The Request ID is a unique identifier for this particular Lambda execution. It can be used to identify and trace the execution in the logs.

## Task 8: Return a value derived from the event

Had to change the runtime to python and change the handler to hello_lambda.lambda_handler

```
Status: Succeeded
Test Event Name: CustomInput

Response:
{
  "statusCode": 200,
  "body": "{\"message\": \"Hello, Otago! Hello, Otago! Hello, Otago!\", \"repeated\": 3}"
}

The area below shows the last 4 KB of the execution log.

Function Logs:
START RequestId: 046241a3-afe9-4845-9fbe-02f730e40a55 Version: $LATEST
Received event: {"name": "Otago", "times": 3}
Hello, Otago! Hello, Otago! Hello, Otago!
END RequestId: 046241a3-afe9-4845-9fbe-02f730e40a55
REPORT RequestId: 046241a3-afe9-4845-9fbe-02f730e40a55	Duration: 1.81 ms	Billed Duration: 110 ms	Memory Size: 128 MB	Max Memory Used: 38 MB	Init Duration: 107.99 ms

Request ID: 046241a3-afe9-4845-9fbe-02f730e40a55
```
Output from running 

The function returns **`Hello, world!`** because the original Test11 event does not contain a `name` field. The code uses `"world"` as the default value when `name` is missing. It does not crash because the function is designed to use default values for missing fields.

# Part C – Event-Driven Lambda: Reacting to S3

## Task 9: Author a function from scratch

<img width="924" height="726" alt="image" src="https://github.com/user-attachments/assets/c78bea08-8f30-4898-9e97-ea4abc3d29e0" />

## Task 10: Create a bucket for events

<img width="962" height="715" alt="image" src="https://github.com/user-attachments/assets/70429be5-808d-4eb8-a02e-59ffdaebda9e" />

## Task 11: Replace the starter code

<img width="936" height="643" alt="image" src="https://github.com/user-attachments/assets/acfcb904-92dc-4f34-ad95-aaf91c132b0a" />

## Task 12: Add an S3 trigger

<img width="911" height="740" alt="image" src="https://github.com/user-attachments/assets/0f3ec50c-5f10-4907-809e-9d5e4d8d0afc" />

<img width="945" height="506" alt="image" src="https://github.com/user-attachments/assets/cf6dce59-05e0-4872-83c7-217c45720c97" />

## Task 13: Trigger the function by using the bucket

<img width="705" height="760" alt="image" src="https://github.com/user-attachments/assets/8657a7aa-1c53-4c9d-b219-d7decf1b2d59" />

I uploaded and deleted file changes can be seen in the logs.

## Reflection - Q3. What does this code do?

1. **Incoming event:** The event contains information about an S3 bucket and the object that was uploaded or deleted, including the bucket name, filename, and event type.

2. **Upload vs deletion:** The function checks the `eventName`. If it starts with `ObjectCreated`, it treats it as an upload. If it starts with `ObjectRemoved`, it treats it as a deletion.

3. **Returned value:** The function returns a summary of what happened. The returned value is sent back to the service that invoked the Lambda, but for an S3 trigger, S3 does not use the return value. The main useful output is the information printed to the CloudWatch Logs.

# Part D – A Real Pipeline: Copy Objects Between Buckets

## Task 14: Create the two buckets

<img width="911" height="112" alt="image" src="https://github.com/user-attachments/assets/4b9035c5-9536-4afc-b458-16355d5d6882" />

## Task 15: Create the copy function

<img width="932" height="495" alt="image" src="https://github.com/user-attachments/assets/e54b6fdb-1315-4238-92ec-94f211241b95" />

<img width="952" height="795" alt="image" src="https://github.com/user-attachments/assets/10facf61-3841-46da-aa96-d5a117629fbc" />

<img width="956" height="472" alt="image" src="https://github.com/user-attachments/assets/f58d8e7e-8e3a-4c75-8d29-f4407e7004cb" />

<img width="364" height="121" alt="image" src="https://github.com/user-attachments/assets/02c89d0b-93b4-42e7-9ceb-ada054555faf" />

<img width="947" height="775" alt="image" src="https://github.com/user-attachments/assets/60723a62-0a9e-4de1-a892-b10988c8ffde" />

## Task 16: Test the pipeline end to end

<img width="716" height="577" alt="image" src="https://github.com/user-attachments/assets/fb8a0133-f903-43b6-bd09-ac8d41091cc9" />

I copied f1.txt in the source bucket and it appeared in the dest

<img width="709" height="537" alt="image" src="https://github.com/user-attachments/assets/c13ab003-34aa-4be6-906f-0ef345eb4050" />

<img width="682" height="720" alt="image" src="https://github.com/user-attachments/assets/cdef0814-7627-4399-b029-750e380f3963" />

I copied 3 png's and they appeared.

## Reflection

### 1. On-premises infrastructure

On-premises, this workflow would require a server running a scheduled script or service. A cron job could periodically check for new files and run a copy script. The server, script, scheduling, and monitoring would all need to be managed.

### 2. 10,000 files in one minute

Lambda would automatically scale by running multiple function instances concurrently to process the files. A single server running a copy script could become overloaded with CPU, memory, network, or disk usage and create a backlog.

### 3. Environment variable

- The same code can be used in different environments by changing DEST_BUCKET without changing the code.
- If the bucket name changes, the configuration can be updated without modifying and redeploying the function.

### 4. Minimal S3 policy

The function needs:

- s3:GetObject on arn:aws:s3:::SOURCE_BUCKET/*
- s3:PutObject on arn:aws:s3:::DESTINATION_BUCKET/*

### 5. Destination bucket does not exist

copy_object() fails because the destination bucket does not exist. The error is caught by the except block, logged to CloudWatch, and then re-raised with raise, causing the Lambda invocation to fail.

You would notice the failure by checking Lambda errors or CloudWatch logs.

## Task 17: Tear everything down

I used AI to generate a script do delete everything

<img width="410" height="702" alt="image" src="https://github.com/user-attachments/assets/18ce4bdb-7da5-4a17-b327-95f6c7a3769b" />

