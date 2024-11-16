### **Completed (Completely tested and working)**
- Allow users to register and create profiles.
- Provide tools for planning and selecting destinations, dates, and flight options.

| **Requirement**  | **Test Case Description**                                    | **Test Type**          | **Test Source** |
|------------------|------------------------------------------------------------- |------------------------|-----------------|
| FR 1.1           | Test the registration functionality of the user                             | Unit testing           | [Test Case1.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase1.1.xlsx)    |
| FR 1.2           | Test registration functionality with missing or invalid fields                                             | Unit testing           | [Test Case1.2](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase1.2.xlsx)    |
| FR 1.3           | Test registration functionality with edge cases (long names, complex passwords, rare email formats)                   | Unit testing           | [Test Case1.3](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase1.3.xlsx)   |
| FR 2.1           | Test for registration with unique information         |   Unit testing         | [Test Case2.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase2.1.xlsx)   |
| FR 2.2           | Test for registration with duplicate email fields             | Unit testing           | [Test Case2.2](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase2.2.xlsx)    |
| FR 2.3           | Test for registration with blank fields         | Unit testing           | [Test Case2.3](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase2.3.xlsx)   |
| FR 3.1           | Verify that the user can select a destination and navigate through available options.         |   Automated UI testing         | [Test Case3.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase3.1.xlsx)   |
| FR 3.2           | Verify the system's response when attempting to select an unavailable destination option.            | Automated UI testing           | [Test Case3.2](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase3.2.xlsx)    |
| FR 4.1           | Complete a destination search with valid criteria        | Automated UI testing           | [Test Case4.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase4.1.xlsx)   |


### **Completed (Has tests but needs more tests or fixes)**
- Offer search and filter functionality for flight options.
- Ensure a clean and intuitive user interface for seamless navigation and flight management.

| **Requirement**  | **Test Case Description**                                    | **Test Type**          | **Test Source** |
|------------------|------------------------------------------------------------- |------------------------|-----------------|
| FR 6.1           | Interact with UI elements to complete a registration and search and filter functionality | Unit testing   | [Test Case6.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase6.1.xlsx)    |
| FR 6.2           | Handle cases where UI elements fail to respond          | Unit testing           | [Test Case6.2](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase6.2.xlsx)    |
| FR 6.3           | Test UI responsiveness on uncommon screen resolutions      | Unit testing           | [Test Case6.3](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase6.3.xlsx)   |

### **Completed (Untestable)**
- Offer detailed flight guides for exploring destinations and airlines.
- Offer interactive maps and flight itinerary creation features.
- Offer a built-in checklist feature to help users pack and prepare for their trips, including essential items and documents.
- Store and retrieve user data, including preferences, flight reservations, and itineraries, securely.

### **Completed (Untested)**
- Facilitate real-time booking for flights through integration with airline APIs and confirm payment.

### **Uncompleted**
- Display flight details and schedules in a calendar view to aid in planning.
