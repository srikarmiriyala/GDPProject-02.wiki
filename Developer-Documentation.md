# TRAVEL BUDDY - Flight Booking Project Developer Documentation

This documentation provides comprehensive instructions for setting up, running, and testing the **TRAVEL BUDDY**, which integrates the Amadeus for Developers APIs for flight data. A developer unfamiliar with the project should be able to follow this guide to quickly get the development environment running.

---

## Table of Contents

1. Tools and Services
2. Setting Up the Development Environment
3. Configuring Amadeus API Integration
4. Running the Application
5. Testing the Code
6. Environment Variables
7. Troubleshooting

---

## Tools and Services

### Tools

- **Node.js** (v14 or above): Required for both frontend and backend.
- **NPM**: Node package manager to install dependencies.
- **NestJS**: Framework for the backend server.
- **Next.js**: Framework for the frontend.
- **MongoDB**: Database for storing flight booking data.
- **Tailwind CSS**: CSS framework used in the frontend.
- **Jest**: Testing framework for both frontend and backend.

### Services

- **Amadeus for Developers**: Provides APIs for accessing flight data.
- **MongoDB (Atlas)**: A cloud-hosted MongoDB service can be used, but local MongoDB is also supported.
- **JWT**: JSON Web Tokens for authentication.

---

## Setting Up the Development Environment

### Prerequisites

Ensure that the following are installed on your system:
- **Node.js** (v14 or above) and **NPM**
- **Git** for cloning the project

### 1. Clone the Repository

Clone the frontend and backend repositories from their respective URLs:

```bash
# Clone frontend
git clone <frontend-repository-url>
cd flight-booking-frontend-main

# Clone backend
git clone <backend-repository-url>
cd flight-booking-backend-main
```

### 2. Install Dependencies

#### Frontend

Navigate to the frontend directory and install dependencies:

```bash
cd flight-booking-frontend-main
npm install
```

#### Backend

Navigate to the backend directory and install dependencies:

```bash
cd flight-booking-backend-main
npm install
```

---

## Configuring Amadeus API Integration

To integrate Amadeus APIs into your project, follow these steps:

### 1. Register for Amadeus for Developers

- Visit the [Amadeus for Developers portal](https://developers.amadeus.com/) and create a free developer account.
- After registration, log in to the portal.

### 2. Create an Application to Obtain API Keys

- In your Amadeus dashboard, navigate to **My Self-Service Workspace**.
- Click on **Create New App**.
- Enter your application details and click on **Create**.
- Your application will be assigned an **API Key** and **API Secret**.

### 3. Set Up Environment Variables

In the backend directory, rename `.env.example` to `.env` and add the following variables:

```plaintext
AMADEUS_CLIENT_ID=your_amadeus_api_key
AMADEUS_CLIENT_SECRET=your_amadeus_api_secret
```

Replace `your_amadeus_api_key` and `your_amadeus_api_secret` with the credentials obtained from Amadeus.

### 4. Install the Amadeus SDK

In the backend directory, install the Amadeus Node.js SDK:

```bash
npm install amadeus
```

### 5. Implement API Calls

In your backend service, initialize the Amadeus client and implement API calls as needed. For example, to search for flights:

```javascript
const Amadeus = require('amadeus');

const amadeus = new Amadeus({
  clientId: process.env.AMADEUS_CLIENT_ID,
  clientSecret: process.env.AMADEUS_CLIENT_SECRET,
});

amadeus.shopping.flightOffersSearch.get({
  originLocationCode: 'NYC',
  destinationLocationCode: 'LON',
  departureDate: '2023-12-01',
  adults: '1',
})
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
```

For more details, refer to the [Amadeus for Developers documentation](https://developers.amadeus.com/self-service).

---

## Running the Application

### Starting the Backend

1. Ensure MongoDB is running locally or set up your MongoDB Atlas account (see [Environment Variables](#environment-variables) for configuration).
2. Start the backend server:

   ```bash
   npm run start:dev
   ```

   The backend server will start at `http://localhost:8000` (or the port specified in the environment file).

### Starting the Frontend

1. Make sure the backend is running.
2. Start the frontend server:

   ```bash
   npm run dev
   ```

   By default, the frontend will run on `http://localhost:3000`.

---

## Testing the Code

### Backend Testing

The backend uses **Jest** for testing. To run tests, navigate to the backend directory and execute:

```bash
npm run test
```

### Frontend Testing

For frontend tests, Jest and React Testing Library are likely configured. Run the following command in the frontend directory:

```bash
npm run test
```

---

## Environment Variables

Environment variables are essential for connecting to external services like Amadeus APIs, MongoDB, and JWT authentication. Both frontend and backend require specific configurations.

### Frontend `.env.local`

In the frontend directory, rename `.env.example` to `.env.local`, and set the following variable:

- **NEXT_PUBLIC_API_URL**: This should be the URL of your backend server.

Example `.env.local` configuration:

```plaintext
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### Backend `.env`

In the backend directory, rename `.env.example` to `.env` and configure the following variables:

- **JWT_SECRET**: A secret key for signing JWT tokens.
- **MONGO_URI**: MongoDB connection string (local or cloud).
- **AMADEUS_CLIENT_ID**: Your Amadeus API Key.
- **AMADEUS_CLIENT_SECRET**: Your Amadeus API Secret.

Example `.env` configuration:

```plaintext
JWT_SECRET=your_jwt_secret
MONGO_URI=mongodb+srv://travelbuddygdp:<db_password>@travelbuddy.475cd.mongodb.net/?retryWrites=true&w=majority&appName=TravelBuddy
AMADEUS_CLIENT_ID=your_amadeus_api_key
AMADEUS_CLIENT_SECRET=your_amadeus_api_secret
```

**Using MongoDB Atlas**:

If you want to use MongoDB Atlas instead of a local MongoDB instance:
1. Go to MongoDB Atlas and create a cluster.
2. Replace `MONGO_URI` with the connection string provided by MongoDB Atlas.
3. Ensure your IP is whitelisted in MongoDB Atlas, and update `username` and `password` in the URI.

---

## Troubleshooting

1. **Amadeus API Authentication Issues**:
   - Ensure that `AMADEUS_CLIENT_ID` and `AMADEUS_CLIENT_SECRET` are correctly set in the `.env` file.
   - Verify that your Amadeus application is active and has not exceeded its usage limits.

2. **MongoDB Connection Issues**:
   - Check if MongoDB is running or if the MongoDB URI is correctly set in the `.env` file 