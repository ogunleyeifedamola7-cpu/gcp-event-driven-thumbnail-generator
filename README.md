# gcp-event-driven-thumbnail-generator
Event-Driven Serverless Thumbnail Generator on Google Cloud (GCP)


📌 Project Overview

Built an automated, event-driven image-processing pipeline on Google Cloud Platform (GCP) that automatically resizes uploaded images into thumbnails and publishes real-time completion notifications—paired with strict Identity and Access Management (IAM) security controls.

🏗️ Architecture & Workflow

1. Cloud Storage (Regional Bucket - us-central1): Stores raw uploaded images and processed 64x64 thumbnails.
2. Eventarc Trigger (google.cloud.storage.object.v1.finalized): Automatically detects new image uploads in real time without manual intervention.
3. Cloud Run Function (2nd Gen - Node.js 22): Runs serverless code using the sharp library to generate resized thumbnails and write them back to the bucket.
4. Cloud Pub/Sub: Publishes an asynchronous event message to a dedicated topic (topic-memories-791) once thumbnail generation succeeds.
5. IAM Least-Privilege Access Control: Audited project permissions and revoked legacy Viewer access from inactive user accounts to secure cloud resources.

🛠️ Technologies & GCP Services Used

• Compute: Google Cloud Run Functions (2nd Gen)
• Storage: Google Cloud Storage (GCS)
• Messaging & Events: Google Cloud Pub/Sub, Eventarc
• Security: Google Cloud IAM
• Runtime & Libraries: Node.js 22, @google-cloud/storage, @google-cloud/pubsub, sharp

✅ Verification & Results

• Verified automated function execution by uploading test images to the Cloud Storage bucket and confirming automatic thumbnail creation.
• Verified project security posture by removing unauthorized IAM principal bindings.
• Lab Score: 100/100 (Set Up an App Dev Environment on Google Cloud: Challenge Lab)
