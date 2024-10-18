# Test Plan for Travel Buddy Application

## Introduction

### Purpose of the Document
This document outlines the test plan for the Travel Buddy application, detailing the approach to validate the functionality, performance, and usability of the system. It serves as a reference for the testing team and stakeholders to ensure that the application meets the specified requirements.

### Summary of the Goals of the Test Plan
The primary goals of this test plan are to:
- Validate the functional requirements of the Travel Buddy application.
- Ensure the application provides a seamless user experience in travel planning and booking.
- Identify any defects in the application before its release.

### Constraints
- Limited testing time frame due to project deadlines.
- Availability of required tools and resources.
- Dependencies on third-party APIs for flight booking and information retrieval.

### References
- [Project Charter](https://github.com/srikarmiriyala/GDPProject-02/wiki/Project-Charter-(Iteration-1))
- [Functional Requirements List (Iteration 2)](https://github.com/srikarmiriyala/GDPProject-02/wiki/Functional-Requirements-List-(Iteration-2))

## Functional Requirements

1. User Registration and Profile Creation
2. Planning and Selecting Destinations, Dates, and Flight Options
3. Interactive Maps and Flight Itinerary Creation
4. Flight Guides for Destinations and Airlines
5. Real-time Flight Booking
6. Flight Details and Schedules in Calendar View
7. User Data Storage and Retrieval
8. User Interface Design
9. Search and Filter Functionality
10. Built-in Packing Checklist Feature

## Features to be Tested

### Grouped Functional Requirements:
1. **User Management**
   - User Registration and Profile Creation
   - Handling Invalid or Duplicate Data during Registration

2. **Flight Planning and Booking**
   - Planning and Selection Tools
   - Real-time Flight Booking
   - Search and Filter Functionality

3. **User Interface**
   - Interactive Maps and Itinerary Creation
   - Calendar View for Flight Details
   - User Interface Design

4. **Packing Checklist**
   - Built-in Checklist Feature

## Features Not to be Tested

1. **Integration with External Systems**
   - Third-party API stability and performance will not be tested directly. This is because the scope is limited to the Travel Buddy application. 
   
2. **User Interface Localization**
   - Testing for different languages and localizations will not be performed in this iteration due to time constraints.

## Approach

### Required Tools
- Test Management Tool (e.g., JIRA, TestRail)
- Automation Testing Tools (e.g., Selenium, Postman for API testing)

### Methods
- **Unit Testing:** For individual components (e.g., registration module).
- **Black Box Testing:** For functional testing of the overall application.
- **UI Testing:** To ensure the interface meets design specifications.
- **Integration Testing:** To validate interaction with external APIs (e.g., for flight booking).

## Test Deliverables

### Test Cases

1. **User Registration and Profile Creation**
   - **How it will be tested:** 
     - Valid registration with all required fields.
     - Invalid registration with missing fields or incorrect formats.
   - **Test Cases:**
     - **General Cases:** Successful registration.
     - **Error Cases:** Registration with duplicate email.
     - **Edge Cases:** Registration with special characters in the username.
   - **Pass/Fail Criteria:** Registration must complete successfully without errors for valid input, and appropriate error messages must be displayed for invalid input.

2. **Handling Invalid or Duplicate Data during User Registration**
   - **How it will be tested:** 
     - Attempt registration with duplicate or invalid data.
   - **Test Cases:**
     - **General Cases:** Attempting to register an existing user.
     - **Error Cases:** Invalid email format.
     - **Edge Cases:** Boundary cases for username length.
   - **Pass/Fail Criteria:** The application should prevent registration and display the correct error messages.

3. **Planning and Selection Tools**
   - **How it will be tested:** 
     - Test the functionality of selecting destinations, dates, and flight options.
   - **Test Cases:**
     - **General Cases:** Successful selection of a destination and dates.
     - **Error Cases:** Attempting to select past dates.
     - **Edge Cases:** Selecting maximum allowed number of destinations.
   - **Pass/Fail Criteria:** All valid selections should be processed correctly, and appropriate error messages should be displayed for invalid selections.

4. **Calendar View for Flight Details**
   - **How it will be tested:** 
     - Validate the display of flight details in a calendar format.
   - **Test Cases:**
     - **General Cases:** Successful display of scheduled flights.
     - **Error Cases:** No flights scheduled for the selected date.
     - **Edge Cases:** Handling of overlapping flights.
   - **Pass/Fail Criteria:** The calendar should accurately reflect the user's flight schedule.

5. **User Interface Testing**
   - **How it will be tested:** 
     - Test the layout, navigation, and usability of the user interface.
   - **Test Cases:**
     - **General Cases:** Usability testing with real users.
     - **Error Cases:** Navigation errors.
     - **Edge Cases:** Testing responsiveness on various devices.
   - **Pass/Fail Criteria:** Users should be able to navigate the interface intuitively without confusion.
