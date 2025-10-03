Welcome to the SVSP wiki!

# Web Service Pipeline
(B5) User Authentication & Profile Management
Description

Implement login, signup, and profile management features. Allow users to update their preferences and saved video styles. Ensure authentication tokens are securely managed.

(B6) Credit System & PayPal Integration
Description

Develop a credit-based system where users purchase credits via PayPal. Credits will be deducted when generating viral clips. Ensure PayPal API integration and proper transaction logging.

(B7) Video Style Customization
Description

Add frontend and backend functionality for users to choose or customize their video style (e.g., font, subtitle color, transitions). Persist style preferences per user profile.

(B8) Video Generation Job Queue
Description

Implement an async job queue (e.g., Celery, RQ, or FastAPI background tasks) to handle heavy video processing. Provide job status endpoints so the frontend can show progress.

(B9) User Dashboard
Description

Create a dashboard UI for users to view their credit balance, processed videos, and style settings. Include functionality to re-download past generated clips.

(B10) Deployment & Monitoring
Description

Deploy the application on a scalable platform (e.g., AWS, GCP, or DigitalOcean). Add logging, monitoring, and error-tracking systems to ensure reliability.