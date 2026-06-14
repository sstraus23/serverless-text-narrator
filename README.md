# Serverless AI Text Narrator

## Project Overview
An event-driven, serverless cloud application that intercepts text payloads, triggers asynchronous neural text-to-speech conversions, and automates structured audio file routing.

## Architecture
The application runs on a fully serverless, low-latency execution flow:
* **Compute Layer:** An AWS Lambda function built on Node.js 22.x handling ES modules and programmatic SDK integrations.
* **AI Synthesis:** Connects natively to Amazon Polly to convert raw string payloads into lifelike speech outputs.
* **Storage Tier:** Automatically delivers and hosts the synthesized MP3 files within an Amazon S3 target bucket with appropriate content-type headers.

## Technical Stack
* **Cloud Platform:** AWS (Lambda, Amazon Polly, Amazon S3, IAM, CloudWatch)
* **Languages & Runtimes:** Node.js (JavaScript, AWS SDK v3)

## Security & Governance Realities
* **Least-Privilege Execution:** Rather than leveraging broad administrative administrative access, the application utilizes a highly locked-down IAM execution role. 
* **Granular Policies:** Explicitly authored micro-policies restricting the Lambda runtime to target-specific actions: `polly:SynthesizeSpeech` and `s3:PutObject` restricted exclusively to the project's audio bucket ARN.
