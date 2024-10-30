# Travel Buddy Test Plan

## 1. Introduction
This document outlines the testing strategy for the TravelBuddy application, detailing test cases, data requirements, and scenarios for its key functionalities.

## 2. Purpose of the Document
The purpose of this test plan is to verify that the TravelBuddy application meets its functional requirements, ensuring the proper functioning of user registration, planning and selection tools, calendar views, and user interface (UI) consistency.

## 3. References
- **TravelBuddy:** TravelBuddy aims to streamline travel planning by offering users centralized access to trip management tools. Key features include user registration, destination planning, scheduling, and a responsive, user-friendly interface.
- **Link to Functional Requirements:** [Functional Requirements List](https://github.com/srikarmiriyala/GDPProject-02/wiki/Functional-Requirements-List-(Iteration-2))

## 4. Features to be Tested
The primary functional requirements are organized by feature categories as follows:

| **Feature Description**                              | **List of Functional Requirements**        |
|-----------------------------------------------------|--------------------------------------------|
| User Registration                                    | FR 1.1, FR 1.2, FR 1.3                     |
| Duplicate and Invalid Data Handling during user registration. | FR 2.1, FR 2.2, FR 2.3                    |
| Planning and Selection Tools (Version 1)            | FR 3.1, FR 3.2, FR 3.3                     |
| Planning and Selection Tools (Version 2)            | FR 4.1, FR 4.2, FR 4.3                     |
| Calendar View                                       | FR 5.1, FR 5.2, FR 5.3                     |
| User Interface and Navigation                        | FR 6.1, FR 6.2, FR 6.3                     |


- **Initial version of the registration test case**
  - Register with valid information.
  - Attempt registration with missing or invalid fields.
  - Test with long names, complex passwords, or rare email formats.
  
- **Test case for handling invalid or duplicate data during user registration.**
  - Register with unique information.
  - Register with duplicate email or blank fields.
  - Multiple registrations in a short period with similar data.
  
- **Initial version of the planning and selection tools test case.**
  - Select a destination and navigate through available options.
  - Test with unavailable options.
  - Test with maximum options loaded.
  
- **Second version of the planning and selection tools test case, focusing on error handling and input validation.**
  - Complete a destination search with valid criteria.
  - Input invalid or excessive criteria.
  - Enter edge-case values for each input field.
  
- **Initial version of the calendar view test case.**
  - View calendar for a selected week or month.
  - View when no schedules are available.
  - Test with a large number of scheduled entries.
  
- **Initial version of the user interface test case.**
  - Interact with UI elements to complete a registration.
  - Handle cases where UI elements fail to respond.
  - Test UI responsiveness on uncommon screen resolutions.

## 5. Features Not to be Tested
| **Feature Description**                              | **List of Functional Requirements** | **Rationale**                                                        |
|-----------------------------------------------------|-------------------------------------|---------------------------------------------------------------------|
| Real-Time Booking and Payment Integration            | Not applicable                      | The initial release does not include real-time booking and payment processing. |
| Interactive Maps and Detailed Flight Guides         | Not applicable                      | Maps and guides are planned for future releases, as they are auxiliary to core functionality. |
| Advanced Search and Filter for Flights               | Not applicable                      | Basic search and selection capabilities will be provided, with advanced filtering deferred. |
| User Data Storage and Security Validation            | Not applicable                      | Non-functional validation on data storage and encryption will be addressed in later iterations. |
| Built-In Checklist Feature                            | Not applicable                      | The checklist is a supplementary feature and is not a priority for initial testing. |

### Reasons for Exclusions
- **Real-Time Booking and Payment Integration:** Direct integration with airline APIs for real-time booking and payment processing is not in the initial release; focus is on planning and scheduling features.
- **Interactive Maps and Detailed Flight Guides:** While map and guide features may enhance user experience, they are not critical to core functionality and will be deferred to a later stage.
- **Advanced Search and Filter Functionality for Flights:** The initial release will provide basic search and selection capabilities, with advanced filtering planned for future updates.
- **User Data Storage and Security Validation:** Non-functional aspects like encryption and data storage validation will not be covered in detail in this round; functional validation focuses on core features.
- **Built-In Checklist Feature:** The checklist feature, while useful, is an auxiliary feature and is lower priority for initial testing.

## 6. Approach
### Tools
- **Mocha/Jest:** For Unit and Integration testing.
- **MongoDB:** For database validation.

### Methods
- **Unit Testing:** Using Mocha/Jest for validation of individual components such as registration, planning, and calendar tools.
- **Integration Testing:** Validating component interactions, especially user data processing and calendar synchronization.
- **UI Testing:** Testing using Mocha for user interactions, such as planning tool navigation, calendar viewing, and UI responsiveness.

## 7. Test Deliverables

### Initial version of the registration test case
- **How it will be tested:**
  - Test registration by validating each input field (name, email format, password complexity) against the requirements.
  - Test success with valid inputs and failure with incorrect or incomplete inputs.

- **Test Cases:**
  - **General cases:** Register with valid information.
  - **Error cases:** Attempt registration with missing or invalid fields.
  - **Edge cases:** Test with long names, complex passwords, or rare email formats.

- **Pass/Fail Criteria:** Registration succeeds only with valid inputs; all fields are validated properly.

### Test case for handling invalid or duplicate data during user registration
- **How it will be tested:**
  - Test for rejection of invalid data formats, such as existing email, missing password, or unformatted email.
  - Check for duplicate entry rejection.

- **Test Cases:**
  - **General cases:** Register with unique information.
  - **Error cases:** Register with duplicate email or blank fields.
  - **Edge cases:** Multiple registrations in a short period with similar data.

- **Pass/Fail Criteria:** The system only allows unique and properly formatted data entries.

### Initial version of the planning and selection tools test case
- **How it will be tested:**
  - Verify that planning tools (e.g., destination selectors) are accessible and display options correctly.
  - Test for smooth selection and usability in different scenarios.

- **Test Cases:**
  - **General cases:** Select a destination and navigate through available options.
  - **Error cases:** Test with unavailable options.
  - **Edge cases:** Test with maximum options loaded.

- **Pass/Fail Criteria:** Users should access and select planning tools without issues.

### Second version of the planning and selection tools test case, focusing on error handling and input validation
- **How it will be tested:**
  - Check error handling when users input invalid data or exceed limits.
  - Validate that the tools properly restrict and guide user input.

- **Test Cases:**
  - **General cases:** Complete a destination search with valid criteria.
  - **Error cases:** Input invalid or excessive criteria.
  - **Edge cases:** Enter edge-case values for each input field.

- **Pass/Fail Criteria:** Input validation restricts users to valid options; errors are handled gracefully.

### Initial version of the calendar view test case
- **How it will be tested:**
  - Test calendar display for flight schedules, verifying that times and details align with user-selected preferences.
  - Test interactivity, such as clicking on a date for more information.

- **Test Cases:**
  - **General cases:** View calendar for a selected week or month.
  - **Error cases:** View when no schedules are available.
  - **Edge cases:** Test with a large number of scheduled entries.

- **Pass/Fail Criteria:** The calendar should display accurate, timely schedules without interface lag.

### Initial version of the user interface test case
- **How it will be tested:**
  - Validate the layout, alignment, and functionality of UI elements.
  - Check responsiveness on different screen sizes and browsers.

- **Test Cases:**
  - **General cases:** Interact with UI elements to complete a registration.
  - **Error cases:** Handle cases where UI elements fail to respond.
  - **Edge cases:** Test UI responsiveness on uncommon screen resolutions.

- **Pass/Fail Criteria:** UI elements display consistently and respond as expected across devices.

## Test Cases Overview

### Initial version of the registration test case
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 1.1          | Test the registration functionality of the user | Unit           | Sowmya Reddy Allugari | 10/08/2024    |
| FR 1.2          | Test registration functionality with missing or invalid fields | Unit           | Sowmya Reddy Allugari | 10/12/2024    |
| FR 1.3          | Test registration functionality with edge cases (long names, complex passwords, rare email formats) | Unit           | Sowmya Reddy Allugari | 10/15/2024    |

### Test case for handling invalid or duplicate data during user registration
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 2.1          | Test for registration with unique information | Integration    | Namburi, Nishchala    | 10/15/2024    |
| FR 2.2          | Test for registration with duplicate email or blank fields | Integration    | Namburi, Nishchala    | 10/18/2024    |
| FR 2.3          | Test for handling multiple registration attempts with similar data in a short time period | Integration    | Namburi, Nishchala    | 10/18/2024    |

### Planning and Selection Tools - Initial
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 3.1          | Verify that the user can select a destination and navigate through available options | Unit           | Sai Srikar Miriyala    | 10/20/2024    |
| FR 3.2          | Verify the system's response when attempting to select an unavailable destination option | Unit           | Sai Srikar Miriyala    | 10/20/2024    |
| FR 3.3          | Verify the system's performance and usability when maximum destination options are loaded | Unit           | Sai Srikar Miriyala    | 10/22/2024    |

### Planning and Selection Tools - Second Version
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 4.1          | Complete a destination search with valid criteria | Integration    | Devarapally, Udaykiranreddy | 10/22/2024    |
| FR 4.2          | Handle invalid or excessive criteria in destination search | Integration    | Devarapally, Udaykiranreddy | 10/24/2024    |
| FR 4.3          | Enter edge-case values for each input field | Integration    | Devarapally, Udaykiranreddy | 10/24/2024    |

### Calendar View
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 5.1          | View calendar for a selected week or month | Unit           | Bhupathi Lakshmi Pravallika | 11/20/2024    |
| FR 5.2          | View calendar when no flight schedules available | Unit           | Bhupathi Lakshmi Pravallika | 11/26/2024    |
| FR 5.3          | View calendar with a large number of scheduled entries | Integration    | Bhupathi Lakshmi Pravallika | 11/28/2024    |

### User Interface
| **Requirement** | **Test Case Description** | **Test Type** | **Person Responsible** | **Completed** |
|-----------------|---------------------------|----------------|-----------------------|---------------|
| FR 6.1          | Interact with UI elements to complete a registration | UI             | Kanakala, Yaswanth     | 11/05/2024    |
| FR 6.2          | Handle cases where UI elements fail to respond | UI             | Kanakala, Yaswanth     | 11/08/2024    |
| FR 6.3          | Test UI responsiveness on uncommon screen resolutions | UI             | Kanakala, Yaswanth     | 11/16/2024    |
