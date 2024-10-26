# TravelBuddy Test Plan

## 1. Introduction
This document outlines the testing strategy for the TravelBuddy application, detailing test cases, data requirements, and scenarios for its key functionalities.

## 2. Purpose of the Document
The purpose of this test plan is to verify that the TravelBuddy application meets its functional requirements, ensuring the proper functioning of user registration, planning and selection tools, calendar views, and user interface (UI) consistency.

## 3. Summary of the Goals of the Test Plan
- Validate user registration and authentication functionalities.
- Ensure the planning and selection tools work effectively for users to plan and choose destinations.
- Test the calendar view for displaying trip schedules and activities.
- Confirm the user interface provides a consistent and responsive experience across devices.
- Evaluate limited non-functional aspects such as performance.


## 4. References
- **TravelBuddy**: TravelBuddy aims to streamline travel planning by offering users centralized access to trip management tools. Key features include user registration, destination planning, scheduling, and a responsive, user-friendly interface.
- **Link to Functional Requirements**: [Functional Requirements](https://github.com/srikarmiriyala/GDPProject-02/wiki)

## 5. Features to be Tested
| **Feature Description**              | **List of Functional Requirements**      |
|--------------------------------------|------------------------------------------|
| User Registration                    | FR 1.1, FR 1.2                           |
| Planning and Selection Tools         | FR 2.1, FR 2.2                           |
| Calendar View                        | FR 3.1                                   |
| User Interface (UI)                  | FR 4.1, FR 4.2                           |

The primary functional requirements are organized by feature categories as follows:

### 1. System Registration and Authentication
- The system SHALL validate user-provided personal information during registration, such as name, email, and password.
- The system SHALL prevent registration with invalid or duplicate data entries.

### 2. Planning and Selection Tools
- The system SHALL provide accessible tools for users to plan and select destinations effectively.
- The system SHALL validate user inputs and handle errors gracefully within the selection tools.

### 3. Calendar View
- The system SHALL present a calendar view displaying relevant scheduling details, such as trip dates and activities.

### 4. User Interface (UI)
- The system SHALL display a consistent, responsive UI, allowing users to navigate and interact with TravelBuddy features without interface errors.

## 6. Features Not to be Tested
| **Feature Description**              | **List of Functional Requirements**      | **Rationale**                                                                                      |
|--------------------------------------|------------------------------------------|----------------------------------------------------------------------------------------------------|
| Real-Time Booking and Payment Integration | Not applicable                     | The initial release does not include real-time booking and payment processing.                     |
| Interactive Maps and Detailed Flight Guides | Not applicable                  | Maps and guides are planned for future releases, as they are auxiliary to core functionality.      |
| Advanced Search and Filter for Flights  | Not applicable                    | Basic search and selection capabilities will be provided, with advanced filtering deferred.        |
| User Data Storage and Security Validation | Not applicable                  | Non-functional validation on data storage and encryption will be addressed in later iterations.    |
| Built-In Checklist Feature           | Not applicable                         | The checklist is a supplementary feature and is not a priority for initial testing.                |

- **Real-Time Booking and Payment Integration**  
  *Reason*: Direct integration with airline APIs for real-time booking and payment processing is not in the initial release; focus is on planning and scheduling features.
  
- **Interactive Maps and Detailed Flight Guides**  
  *Reason*: While map and guide features may enhance user experience, they are not critical to core functionality and will be deferred to a later stage.
  
- **Advanced Search and Filter Functionality for Flights**  
  *Reason*: The initial release will provide basic search and selection capabilities, with advanced filtering planned for future updates.
  
- **User Data Storage and Security Validation**  
  *Reason*: Non-functional aspects like encryption and data storage validation will not be covered in detail in this round; functional validation focuses on core features.
  
- **Built-In Checklist Feature**  
  *Reason*: The checklist feature, while useful, is an auxiliary feature and is lower priority for initial testing.
## 7. Approach

### Tools
- **Mocha/Jest**: For Unit and Integration testing.
- **MongoDB**: For database validation.

### Methods
- **Unit Testing**: Using Mocha/Jest for validation of individual components such as registration, planning, and calendar tools.
- **Integration Testing**: Validating component interactions, especially user data processing and calendar synchronization.
- **UI Testing**: Testing using Mocha for user interactions, such as planning tool navigation, calendar viewing, and UI responsiveness.

## 8. Test Deliverables
### System Registration and Authentication

#### 1. Initial Version of the Registration Test Case
**How it will be tested:**
- Test registration by validating each input field (name, email format, password complexity) against the requirements.
- Test success with valid inputs and failure with incorrect or incomplete inputs.

**Test Cases:**
- **General cases:** Register with valid information.
- **Error cases:** Attempt registration with missing or invalid fields.
- **Edge cases:** Test with long names, complex passwords, or rare email formats.

**Pass/Fail Criteria:** Registration succeeds only with valid inputs; all fields are validated properly.

#### 2. Test Case for Handling Invalid or Duplicate Data During User Registration
**How it will be tested:**
- Test for rejection of invalid data formats, such as existing email, missing password, or unformatted email.
- Check for duplicate entry rejection.

**Test Cases:**
- **General cases:** Register with unique information.
- **Error cases:** Register with duplicate email or blank fields.
- **Edge cases:** Multiple registrations in a short period with similar data.

**Pass/Fail Criteria:** The system only allows unique and properly formatted data entries.

---

### Planning and Selection Tools

#### 1. Initial Version of the Planning and Selection Tools Test Case
**How it will be tested:**
- Verify that planning tools (e.g., destination selectors) are accessible and display options correctly.
- Test for smooth selection and usability in different scenarios.

**Test Cases:**
- **General cases:** Select a destination and navigate through available options.
- **Error cases:** Test with unavailable options.
- **Edge cases:** Test with maximum options loaded.

**Pass/Fail Criteria:** Users should access and select planning tools without issues.

#### 2. Second Version of the Planning and Selection Tools Test Case, Focusing on Error Handling and Input Validation
**How it will be tested:**
- Check error handling when users input invalid data or exceed limits.
- Validate that the tools properly restrict and guide user input.

**Test Cases:**
- **General cases:** Complete a destination search with valid criteria.
- **Error cases:** Input invalid or excessive criteria.
- **Edge cases:** Enter edge-case values for each input field.

**Pass/Fail Criteria:** Input validation restricts users to valid options; errors are handled gracefully.

---

### Calendar View

#### 1. Initial Version of the Calendar View Test Case
**How it will be tested:**
- Test calendar display for flight schedules, verifying that times and details align with user-selected preferences.
- Test interactivity, such as clicking on a date for more information.

**Test Cases:**
- **General cases:** View calendar for a selected week or month.
- **Error cases:** View when no schedules are available.
- **Edge cases:** Test with a large number of scheduled entries.

**Pass/Fail Criteria:** The calendar should display accurate, timely schedules without interface lag.

---

### User Interface (UI)

#### 1. Initial Version of the User Interface Test Case
**How it will be tested:**
- Validate the layout, alignment, and functionality of UI elements.
- Check responsiveness on different screen sizes and browsers.

**Test Cases:**
- **General cases:** Interact with UI elements to complete a registration.
- **Error cases:** Handle cases where UI elements fail to respond.
- **Edge cases:** Test UI responsiveness on uncommon screen resolutions.

**Pass/Fail Criteria:** UI elements display consistently and respond as expected across devices.

### System Registration and Authentication


| **Requirement** | **Test Case Description**                                   | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|-------------------------------------------------------------|---------------|-------------------------|---------------|
| FR 1.1          | Validate user-provided personal information (name, email, password) during registration | Unit          |  Sowmya Reddy Allugari                      |  Nov 10 2024             |
| FR 1.2          | Prevent registration with invalid or duplicate data entries | Unit          |     Nishchala            |  Nov 15 2024                      | 

### Planning and Selection Tools
| **Requirement** | **Test Case Description**                                   | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|-------------------------------------------------------------|---------------|-------------------------|---------------|
| FR 2.1          | Provide tools for destination planning and selection, including dates and flight options | Functional  | Sai Srikar Miriyala   |  Nov 20 2024                                    |
| FR 2.2          | Validate error handling and input limits within planning tools | Functional |  Udaykiranreddy Devarapally  | oct 02 2024          |


### Calendar View
| **Requirement** | **Test Case Description**                                    | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|----------------------------------------------------------------|---------------|-------------------------|---------------|
| FR 3.1          | Display flight details and schedules in a calendar view to support planning | UI          | Lakshmi Pravalika Bhupathi                        | oct 15 2024            |



### User Interface (UI)
| **Requirement** | **Test Case Description**                                      | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|-----------------------------------------------------------------|---------------|-------------------------|---------------|
| FR 4.1          | Ensure a clean, intuitive user interface for seamless navigation and flight management | UI        | Yashwanth Kanakala                        |  oct 20 2024             |
| FR 4.2          | Confirm UI responsiveness and functionality across screens     | UI           | Yashwanth Kanakala                       | oct 20 2024              |



