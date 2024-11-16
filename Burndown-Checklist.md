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
- Display flight details and schedules in a calendar view to aid in planning.
- Ensure a clean and intuitive user interface for seamless navigation and flight management.

| **Requirement**  | **Test Case Description**                                    | **Test Type**          | **Test Source** |
|------------------|------------------------------------------------------------- |------------------------|-----------------|
| FR 5.1           | View calendar for a selected week or month                   | Unit testing           | [Test Case5.1](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase5.1.xlsx)    |
| FR 5.2           | View calendar when no flight schedules available             | Unit testing           | [Test Case5.2](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase5.2.xlsx)    |
| FR 5.3           | View calendar with a large number of scheduled entries       | Unit testing           | [Test Case5.3](https://github.com/srikarmiriyala/GDPProject-02/blob/main/test-cases/TestCase5.3.xlsx)   |

### **Completed (Untestable)**
- Offer detailed flight guides for exploring destinations and airlines.
- Offer interactive maps and flight itinerary creation features.
- Offer a built-in checklist feature to help users pack and prepare for their trips, including essential items and documents.
- Store and retrieve user data, including preferences, flight reservations, and itineraries, securely.

### **Completed (Untested)**
- Facilitate real-time booking for flights through integration with airline APIs and confirm payment.

### **Uncompleted**
- 
- Offer search and filter functionality for flight options.
