# Octaview: Streamlining Hiring with Seamless Integration

Octaview is a B2B SaaS platform designed to revolutionize the hiring process. It provides a comprehensive suite of tools for managing job listings, candidate applications, interviews, and more, all seamlessly integrated into your existing company website.


## Architecture Overview

![Octaview Architecture](./68747470733a2f2f6f637461766965772d646174612e73332e61702d736f7574682d312e616d617a6f6e6177732e636f6d2f696d616765732f6469616772616d2d6578706f72742d332d362d323032352d395f35335f30342d504d2e706e67.png)

## Project Status & Security Considerations

Octaview is an early personal project developed as part of my
software engineering learning journey. It reflects my understanding
of distributed systems, cloud infrastructure, real-time collaboration,
and SaaS architecture at the time of development.

The current implementation uses API key-based authentication for
third-party website integration. I recognize the security limitations
of exposing API keys in client-side applications.

If revisiting this project today, I would redesign the authentication
and authorization architecture using OAuth 2.0, OpenID Connect,
short-lived access tokens, scoped permissions, and appropriate
server-side credential management.

This repository is preserved as a demonstration of my earlier
engineering work and is not intended for production use in its
current state.

## Key Features:

- **Effortless Integration**: Embed Octaview's job application UI directly into your website using our easy-to-install npm package.
- **Centralized Job Management**: Create and manage job listings through a user-friendly dashboard.
- **Automated Candidate Management**: Streamline the application process and automate candidate communication with email notifications at each stage.
- **Efficient Interview Scheduling**: Schedule interviews with ease and manage candidate availability.
- **Integrated Video Interviewing**: Conduct remote interviews with built-in video conferencing and collaborative code editing.
- **Collaborative Code Editor**: Utilize Monaco Editor with Yjs for real-time collaborative code editing during technical interviews.
- **API Key Validation**: Each request is validated using an API key for added security.
- **Secure Payment Processing**: Integrate with Stripe for secure token-based payments. Each applicant submission costs one token.
- **Robust Infrastructure**: Built on a scalable and reliable architecture utilizing AWS, GCP, Vercel, and other leading technologies.
- **Dockerized Deployment**: All components are containerized using Docker for easy deployment and scalability.
- **Multi-Cloud Architecture**: Leverages the strengths of different cloud providers (AWS, GCP) for optimized performance and cost-efficiency.

## Technical Details:

- **Frontend**: React, JS/TS Library
- **Backend**: Express.js (Node.js)
- **Database**: PostgreSQL (Submission Storage), MongoDB Atlas (CRUD Operations)
- **Job Queue & Cache**: Redis
- **Video Interviewing**: Yjs Signaling Server (AWS EC2), Judge (GCP Compute Engine)
- **Cloud Providers**: AWS (EC2, S3), GCP, Vercel
- **Payment Gateway**: Stripe
- **Authentication**: API Key-based, Stripe for token-based payments
- **Containerization**: Docker
- **Deployment**: AWS, GCP, Vercel

## Related Repositories

Here are some key repositories related to the Octaview project:

1. **[Octaview-library](https://github.com/mammenmathewz/octaview-client-pkg)**: This repository contains the core npm package that enables companies to integrate Octaview's job application UI seamlessly into their websites.

2. **[Octaview-backend](https://github.com/mammenmathewz/OCTAVIEW)**: The backend server that powers Octaview. Built with Express.js, it handles candidate applications, job management, API key validation, and integrates with other services like Stripe for secure payment processing.

3. **[Octview-cloud-compiler](https://github.com/mammenmathewz/octview-cloud-compiler)**: This repository contains the video interviewing platform for Octaview, which includes real-time collaborative code editing with Monaco Editor and Yjs for technical interviews.

4. **[octaview-frontend-ui](https://github.com/mammenmathewz/OCTAVIEW-CLIENT)**: The React-based frontend that powers the user interface for job applications, candidate management, and interview scheduling.

5. **[Crdt-signaler-yjs](https://github.com/mammenmathewz/crdt-signaler-yjs)**: A repository for setting up and integrating the CRDT signaling server using Yjs, which powers real-time collaborative editing and communication during video interviews.

## Installation and Integration:

### 1. Install the npm package:

```bash
npm install octaview-library
```
### 2. Integrate the library into your website:
```
import React from 'react';
import OctaviewClient from 'octaview-client';

function App() {
  const props = {
    url: "http://localhost:3030/jobs",
    background: "#f0f0f0",
    textColor: "#000000",
    buttonColor: "#007bff",
    api: "YOUR_API_KEY", // Replace with your actual API key
    userId: "YOUR_USER_ID"  // Replace with your actual user ID
  };

  return (
    <div>
      <h1>Job Listings</h1>
      <OctaviewClient {...props} />
    </div>
  );
}

export default App;

```
### 3. Configure API Key Authentication:
Obtain your API key from the Octaview dashboard.
Use the API key for authentication when integrating the library.

### 4. Secure Payment Integration (Stripe):
Each applicant submission costs one token. Integrate Stripe’s payment gateway for secure payment handling.

## Getting Started:
-Sign up for an Octaview account:
 Visit [coctview.tech] to create your account.

-Create and manage job listings:
 Use the Octaview dashboard to add and manage your job openings.

-Integrate the library into your website:
 Follow the installation and integration steps outlined above.

 Start hiring!

## Dockerized Deployment
Octaview leverages Docker for containerization, ensuring consistent and reliable deployments across different environments. Each component of the platform is packaged into its own Docker container, making it easy to deploy and scale.

## Multi-Cloud Architecture
Octaview's architecture utilizes a multi-cloud approach, taking advantage of the strengths of different cloud providers:

#### AWS: Used for hosting the main Express backend server and Yjs signaling server (EC2) and S3 for static files.
#### GCP: Used for running the Judge0 code execution environment (Compute Engine).
#### Vercel: Used for deploying and scaling the frontend application.

## This multi-cloud strategy provides benefits such as:

Increased resilience: If one cloud provider experiences an outage, the other parts of the system can still function.
Cost optimization: By selecting the most cost-effective services from different providers, Octaview can optimize its infrastructure costs.
Improved performance: By distributing workloads across different regions and providers, Octaview can improve application performance and reduce latency.

## License:
  

## Support:
For any questions or support, please contact us at mammen999@gmail.com.
