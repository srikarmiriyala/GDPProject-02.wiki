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



