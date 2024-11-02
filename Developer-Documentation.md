# TRAVEL BUDDY - Flight Booking Project Developer Documentation

To set up, operate, and test the **TRAVEL BUDDY**, which combines the Amadeus for Developers APIs for flight data, follow the detailed instructions in this documentation. To get the development environment up and running fast, a developer who is not familiar with the project should be able to follow this approach.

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

### **Backend Testing**

The backend testing focuses on verifying the server logic, API endpoints, database interactions, and core business logic.

#### **Tools Used**
- **Jest**: A testing framework used to run and organize tests, providing functions to mock data and simulate requests.

#### **How to Run Backend Tests**
1. **Navigate to the backend directory** in your project. This is typically where your `package.json` file is located for the backend.

   ```bash
   cd path/to/backend
   ```

2. **Run the Tests**:
   - Execute the following command to run all backend tests:
     ```bash
     npm run test
     ```
   - This command uses Jest to locate test files (usually with `.test.js` or `.spec.js` extensions) and executes them.

#### **Structure of Backend Tests**
Backend tests can be structured as:
- **Unit Tests**: These test individual functions or components of the backend, such as authentication functions, database utilities, or helper functions.
- **Integration Tests**: These verify that different parts of the backend work together, such as an API endpoint interacting with the database.

#### **Example of a Backend Test with Jest**
For example, a simple test for a user registration function might look like this:

```javascript
// register.test.js
const request = require('supertest');
const app = require('./app'); // Import your Express app

describe('User Registration', () => {
    test('should register a user with valid information', async () => {
        const response = await request(app).post('/register').send({
            name: 'Test User',
            email: 'testuser@example.com',
            password: 'password123'
        });
        expect(response.statusCode).toBe(201);
        expect(response.body).toHaveProperty('message', 'User registered successfully');
    });
});
```

#### **Viewing Test Results**
- **PASS**: Indicates the tests were successful.
- **FAIL**: Shows which tests didn’t meet the expected results, providing error messages and stack traces to help diagnose issues.

#### **Generating Code Coverage**
You can run Jest with a coverage flag to see how much of your backend code is covered by tests:

```bash
npm test -- --coverage
```

Jest will output a coverage summary, showing which parts of the codebase have been tested. It will also create a `coverage` folder containing an HTML report for more detailed analysis.

---

### **Frontend Testing**

Frontend testing ensures that the user interface behaves as expected, testing components, user interactions, and visual elements.

#### **Tools Used**
- **Jest**: Used in the frontend to test logic within components, such as helper functions or event handlers.
- **React Testing Library**: A testing library that provides utilities for testing React components by simulating user interactions, such as clicking buttons or filling out forms.

#### **How to Run Frontend Tests**
1. **Navigate to the frontend directory** of your project:
   ```bash
   cd path/to/frontend
   ```

2. **Run the Tests**:
   - Execute the following command to run all frontend tests:
     ```bash
     npm run test
     ```
   - This command triggers Jest to locate and run all `.test.js` or `.spec.js` files in the frontend directory.

#### **Structure of Frontend Tests**
Frontend tests are typically structured as:
- **Unit Tests**: Test individual components or functions. For instance, a test that checks if a form component renders correctly.
- **Integration Tests**: Check if components work together, such as a form submission triggering an API call.

#### **Example of a Frontend Test with React Testing Library**
Below is an example test for a login form component using Jest and React Testing Library:

```javascript
// LoginForm.test.js
import { render, screen, fireEvent } from '@testing-library/react';
import LoginForm from './LoginForm';

test('renders the login form', () => {
    render(<LoginForm />);
    expect(screen.getByLabelText(/username/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/password/i)).toBeInTheDocument();
});

test('submits the form with valid data', () => {
    render(<LoginForm />);
    fireEvent.change(screen.getByLabelText(/username/i), { target: { value: 'testuser' } });
    fireEvent.change(screen.getByLabelText(/password/i), { target: { value: 'password123' } });
    fireEvent.click(screen.getByText(/submit/i));

    // Assume the form submits a success message
    expect(screen.getByText(/login successful/i)).toBeInTheDocument();
});
```

#### **Viewing Test Results**
- **PASS**: Each passed test will show as a green checkmark in the console.
- **FAIL**: Any failed tests will display the expected vs. actual results.

#### **Generating Code Coverage**
Similar to the backend, you can generate a coverage report for the frontend:

```bash
npm test -- --coverage
```

Jest will provide a coverage summary, and you can access a detailed report in the `coverage` folder.

---

### **Summary**
- **Backend Tests**: Focus on server logic, API endpoints, and database interactions. Run `npm run test` in the backend directory.
- **Frontend Tests**: Focus on UI components, user interactions, and state updates. Run `npm run test` in the frontend directory.
- **Code Coverage**: Use `npm test -- --coverage` to see which parts of the code are tested and to improve test coverage as needed.

This setup ensures that both the backend and frontend are tested thoroughly, improving code reliability and user experience. Let me know if you need more details on any specific testing area!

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