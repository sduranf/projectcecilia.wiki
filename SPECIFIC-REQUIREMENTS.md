## 3. Specific Requirements

### 3.1. Functions

- **User Authentication:** The system must allow the user to create and access his own account, linked to his email or username.  
- **User Configuration:** The system must give the user the possibility to update his personal data linked to his account.  
- **Clothing Selection:** The user must be able to select between different basic clothing categories, such as shirts, hoodies or others.  
- **Personalized Images:** The system must allow the user to upload his own personalized images that he can use during the designing process of the clothes.  
- **IA Recommendations:** The system must give the user the possibility of describing what he wants in the design, which will be associated to images in the system that will be suggested to the user.  
- **Automatic Formatting:** The system must perform the automatic formatting to the images uploaded by the user in the case of a personalized design so that it can be used during the designing process.  
- **Visual Editor:** The system must allow the user to use his chosen images and clothing parts to design the final product in his own way, allowing the user to change basic things such as the size and the position of the images.  
- **Design Saving:** The system must allow the user to save his existing clothing designs for future use.  
- **Shopping Cart:** The system must allow the user to add, modify and delete products from his shopping cart before the purchase.  
- **Payment Processing:** The system must be fully integrated with safe payment portals to effectively complete transactions.  
- **Delivery History:** The system must allow the user to visualize his past and ongoing orders or deliveries to check different stuff as their status, date or product details.  
- **User Notifications:** The system must notify the user through the app or the user’s email about the status of his ongoing orders.  
- **Clothing Preview:** The system must allow the user to preview the final result of his clothes after the designing process.  
- **IA Dresser:** The system must allow the user to upload a picture of themselves and make use of the IA API to put the final result of his clothes after the designing process on top of the uploaded picture of the user, to simulate them wearing it.  
- **Delivery Personalization:** The system must allow the user to personalize the details of their delivery, such as the destination, it will also show them details like the cost and the estimated time.  
- **Clothing Search Filters:** The system must allow the user to use different filters such as the color, the price or the popularity to sort through the clothing available in the store in order to find their preferred one.  
- **Rating System:** The system must allow the user to add comments and rate the experience they had with the page and the service.  
- **Admin Panel:** The system must allow the administrators a way of creating, editing and deleting clothes and their variations.  
- **Security and Privacy:** The system will guarantee the user that their data will be protected and their transactions performed under the current laws.  

---

### 3.2. Usability Requirements

- **Max Estimated Time to Complete a Basic Design:** At least 80% of the users should be able to select their clothes, apply a design and preview it in less than 10 minutes for the first time they use the application.  
- **Design Creating Precision:** At least 90% of the users should be able to place their design on top of their clothes precisely with an error margin that’s less than 5 pixels compared to their desired position.  
- **General User Satisfaction:** After surveys about the use of the application, at least 85% of the users should qualify their experience as optimal and effective or superior in a scale of 1 to 5.  
- **Purchase Completion Rate:** At least 75% of the users that add a design to their cart should be able to complete the payment without any further assistance in a time that’s less than 5 minutes starting from checkout.  
- **Compatibility and Stability:** The system should be completely functional and maintain a response time that’s less than 2 seconds in any browser and any device.  

---

### 3.3. Logical Database Requirements

- **LR01** – The system shall store user information including name, email, encrypted password, purchase history, and favorite designs.  
- **LR02** – The system shall store custom designs consisting of images, text, shapes, and patterns, including metadata (creation date, colors, fonts).  
- **LR03** – The system shall record orders with their status, quantity, purchase date, payment method, and link to the selected design.  
- **LR04** – The system shall store both original and processed images for the “Virtual Try-On” module in a secure cloud repository (e.g., AWS S3) with database references.  
- **LR05** – The system shall store inventory data for t-shirts and hoodies, with attributes such as size, base color, availability, and warehouse location.  
- **LR06** – All relationships between entities (users, orders, products, designs, inventory) shall be normalized to avoid redundancy and ensure referential integrity.  
- **LR07** – The system shall record payment transactions with a unique identifier, status, amount, and payment gateway used (Stripe or PayPal).  
- **LR08** – User and transaction data shall comply with ACID integrity to prevent errors in purchases and payments.  
- **LR09** – Design records shall be retrievable for preview even after a purchase is completed.  
- **LR10** – The database shall allow efficient queries to generate personalized recommendations based on purchase history and previous designs.  

---

### 3.4. Constraints

- **C01** – The system shall be developed using Django (Python) as backend and React as frontend, as established in the project architecture.  
- **C02** – The database shall be PostgreSQL, as it is defined for the deployment environment and supports ACID transactions.  
- **C03** – Payment integration shall only be implemented through approved gateways (Stripe and PayPal) to meet PCI DSS security standards.  
- **C04** – Images shall be stored in a cloud service compatible with a CDN to optimize delivery (AWS S3 or equivalent).  
- **C05** – The system shall be accessible from modern browsers (Chrome, Firefox, Safari, Edge) and mobile devices.  
- **C06** – Password storage shall use secure hashing (bcrypt or PBKDF2) and never be stored in plain text.  
- **C07** – The “Virtual Try-On” functionality shall comply with defined processing time limits (maximum 5 seconds per rendering) to avoid affecting user experience.  
- **C08** – User data shall be handled in compliance with the Personal Data Protection Law (Law 1581 of 2012 in Colombia) and GDPR for international clients.  
- **C09** – The system shall support a minimum of 500 concurrent users without significant performance degradation.  
- **C10** – Deployment shall be done in a secure environment with mandatory HTTPS for all communications.  
