**Q) What tasks from the previous iteration plan did not get completed?  Why did they not get completed?**

**Optimizing the controller code**

Reason: The task of optimizing the controller code was not completed due to unexpected bugs discovered during integration testing. These issues required immediate attention and consumed more time than anticipated, pushing the optimization task to the next iteration. 




**Q) Which tasks from the previous iteration plan will you move to this current plan?**

   ->Routes and Controllers for the airports

   ->UI for Account settings page
   
   ->Air control page for booking agent 
   
**Q) An assignment of tasks to each group member**
   
| Student | Task | Verification |
|-----------------|-----------------|-----------------|
| Sai Srikar Miriyala    | Code for pagination wherever required  | Verify that pagination works seamlessly across all pages where large datasets are displayed, such as the airport or flight search results. Check that pagination does not disrupt data loading and maintains accurate results on each page.  |
| Sowmya Reddy Allugari   | Route for air control data and controller code for the same in the backend |   Ensure all API routes are functioning correctly by sending mock requests and verifying proper responses. Conduct integration testing to confirm that air control data is fetched, processed, and stored correctly.  |
| Lakshmi Pravallika Bhupathi   |  Air control page for booking agent  | Perform UI testing on the booking agent page to ensure that the air control page renders correctly and displays accurate data. Ensure that the page interacts correctly with backend services, and any data manipulation is correctly reflected on the front end. |
| Nishchala Namburi  |  Routes and Controllers for the airports fetched from the API   | Test API endpoints to verify that airport data is being fetched and displayed accurately on the frontend. Perform stress testing to ensure the routes handle large volumes of data efficiently and without downtime. |
| Yaswanth Kanakala | Booking agent navbar and displaying demo data for instance  | Verify that the navbar is responsive and intuitive across different devices (desktop, tablet, and mobile). Check that demo data is displayed correctly and updates dynamically based on user interactions.  |
| Udaykiranreddy Devarapally | UI for Account settings page  | Ensure that all UI components, such as input fields, buttons, and dropdowns, are functional and styled according to design guidelines. Test data inputs and verify that changes are saved and displayed accurately upon page refresh.  |



**Q) A concrete plan for demonstrating that every task has been completed.**

1.API Testing and Data Verification: For tasks involving backend routes and controllers, API testing tools like Postman will be used to demonstrate that data is fetched, processed, and displayed correctly.

2.Cross-Device and Cross-Browser Testing: Demonstrate that UI elements (e.g., navbar, account settings page) work consistently across different devices and browsers. 

3.Performance Testing and Load Handling: For tasks involving heavy data handling (e.g., airport routes and pagination), performance testing results will be presented to confirm that the system performs efficiently under load.

4.Usability Testing Results: Feedback from user testing sessions will be presented for tasks that involve user interaction (e.g., booking agent page, account settings). 

5.Code Reviews and Peer Validation: All code changes will be submitted for peer review on GitHub using Pull Requests. The reviews will focus on ensuring adherence to best practices (e.g., SOLID principles) and confirming that each feature is functioning as expected.