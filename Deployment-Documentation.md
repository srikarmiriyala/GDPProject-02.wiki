# Travel Buddy Deployment Document

**Group Topic**: Travel Buddy - Flight Booking System  
**Group Number**: 02 
**Members**: Sai Srikar Miriyala, Sowmya Reddy Allugari, Nishchala Namburi, Yashwanth Kanakala, Lakshmi Pravalika Bhupathi, Udaykiranreddy Devarapally

---

### Table of Contents
1. Requirements for Deploying the Code
2. Steps for Deploying Code to Production

---

## 1. Requirements for Deploying the Code

### Frontend Code Deployment Requirements
For deploying the frontend code of Travel Buddy, which is built with **Next.js**, the setup requires the following:

#### General Setup Requirements
- **Node.js and npm**: Install Node.js (version 16 or higher) and npm to manage dependencies.
- **Environment Variables**: Set up a `.env` file with required API keys, such as for Stripe, Mapbox, and Google Maps.
- **Hosting Platform**: Use a suitable platform for hosting Next.js applications, such as Vercel, AWS Amplify, or DigitalOcean.

#### Detailed Setup
1. **Install Dependencies**: Run the following command to install dependencies.
   ```bash
   npm install
