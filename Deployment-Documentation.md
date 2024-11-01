# Travel Buddy - Flight Booking System Deployment Documentation

**Wiki URL**: [Travel Buddy Deployment Documentation](https://github.com/srikarmiriyala/GDPProject-02/wiki/Travel-Buddy-Deployment-Documentation)  
**Group Topic**: Travel Buddy - Flight Booking System  
**Group Number**: 02  
**Members**: 
Sai Srikar Miriyala, 
Sowmya Reddy Allugari, 
Nishchala Namburi,
Yashwanth Kanakala, 
Lakshmi Pravalika Bhupathi,
Udaykiranreddy Devarapally  

## Table of Contents
1. [Requirements for Deploying the Code](#requirements-for-deploying-the-code)
2. [Steps for Deploying Code to Production](#steps-for-deploying-code-to-production)

---

## Requirements for Deploying the Code

### Frontend Code Deployment Requirements

To deploy the frontend code of Travel Buddy, which is built with Next.js, the following setup is required:

#### General Setup Requirements
1. **Node.js and npm**: Install Node.js (version 16 or higher) and npm to manage dependencies.
2. **Environment Variables**: Set up a `.env` file with required API keys, such as for Stripe, Mapbox, and Google Maps.
3. **Hosting Platform**: Use a platform for hosting Next.js applications, such as Vercel, AWS Amplify, or DigitalOcean.

#### Detailed Setup
1. **Install Dependencies**: Run the following command to install dependencies:
   ```bash
   npm install
2. **Build and Start Commands**:
   - **Build**:
     ```bash
     npm run build
     ```
   - **Start in Production**:
     ```bash
     npm run start:prod
     ```
## Steps a Developer Must Take to Deploy Code to Production

### Deploying Frontend to Vercel
1. **Login to Vercel**: Create an account and log in at [vercel.com](https://vercel.com).
2. **Import Repository**: Select the GitHub repository of your project.
3. **Configure Environment Variables**: Add environment variables for API keys and services used in the `.env` file.
4. **Deploy**: Click the "Deploy" button on Vercel to start the deployment. Vercel will handle the setup and URL creation for production.

### Deploying Backend to AWS EC2

1. **Set Up EC2 Instance**: Launch an EC2 instance and configure it with necessary security groups.
2. **Connect to Instance**: Use SSH to connect to the EC2 instance.
3. **Install Node.js and npm**:
   ```bash
   sudo apt update
   sudo apt install nodejs npm
4. **Clone the Repository**: Clone the backend repository from GitHub.
5. **Install Dependencies**: Run npm install in the project folder
6. **Configure Environment Variables**: Add necessary environment variables in an `.env` file for databases, APIs, and other services.

7. **Run the Application**:
   - **Build**:
     ```bash
     npm run build
     ```
   - **Start in Production**:
     ```bash
     npm run start:prod
     ```

8. **Monitor the Application**: Use monitoring tools like PM2 or systemd to keep the application running continuously.


