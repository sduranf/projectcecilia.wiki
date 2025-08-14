Welcome to the P1---tiendaPRO777 wiki!

# 1. Introduction
This document presents the Software Requirements Specification (SRS) for the development of a web platform for the sale and customization of clothing, mainly t-shirts and hoodies. The goal is to offer users an interactive experience where they can select a base product, customize it by uploading their own designs or with the help of an artificial intelligence system, preview the result, and complete the purchase online.

The system aims to unify in a single environment the product catalog, the customization module, the real-time preview, the shopping cart, and secure payment, ensuring accessibility, scalability, and ease of use for both customers and administrators.

## 1.1 Product Perspective

The system is a web-based e-commerce application with an advanced garment customization module.

<details> <summary>📌 System Interfaces</summary>

Connection to payment gateways (e.g., MercadoPago, still to be defined).

Integration with AI APIs for design generation and preview.

Communication with messaging systems (email or push notifications) to confirm orders and provide updates.

</details> <details> <summary>🖥 User Interfaces</summary>

Responsive web interface accessible from mobile and desktop devices.

Interactive graphic tool for garment customization.

</details> <details> <summary>⚙ Hardware Interfaces</summary>

Web server and database hosted on cloud infrastructure.

Client devices with a modern web browser and internet connection.

</details> <details> <summary>💻 Software Interfaces</summary>

Integration with relational databases (MySQL).

Use of web frameworks (Django) and JavaScript libraries for the customization editor.

</details> <details> <summary>🔐 Communication Interfaces</summary>

Secure connections via HTTPS.

Consumption of REST APIs for AI functionality and external services.

</details> <details> <summary>📂 Memory and Operations</summary>

Optimization to handle multiple concurrent requests.

Cloud storage for images and customized designs.

</details> <details> <summary>🌎 Site Adaptation Requirements</summary>

Regional settings for language, currency, and local payment methods (Colombia).

</details>

## 1.2 Product Functions
The system will have the following main functionalities:
1. View the catalog of base products (t-shirts and hoodies).
2. Select size, color, and type of garment.
3. Upload images or personal designs.
4. Generate designs through AI guided by questions.
5. Preview the design applied to the selected garment.
6. Option to preview on a virtual model or the user’s image.
7. Add customized products to the shopping cart.
8. Manage the shopping cart (modify, delete, update quantities).
9. Secure online payment processing.
10. User registration and login.
11. Manage order history and purchase status.
12. Administration panel for managing products, orders, and users.

## 1.3 User Characteristics
- **Age range and experience:** This program is intended for teenage and adult users interested in customized clothing and online stores.  
- **Educational level or technical expertise:** The educational level or technical expertise of the user is irrelevant to their experience with the program.  
- **Disabilities:** Users with vision-related disabilities may experience difficulty when typing prompts for their potential designs and when viewing these designs.  

## 1.4 Limitations
a) **Regulatory policies:** Intellectual property policies and local AI regulation policies.  
b) **Hardware limitations:** Requirement of a device with internet access.  
c) **Interfaces to other applications:** Possible connection to integrated APIs for image generation.  
d) **Parallel operation:** If multiple design options are set to be shown simultaneously, the program may handle various image generation requests at the same time.  
e) **Audit functions:** Registering generated designs and their respective prompts for quality control.  
f) **Control functions:** Content moderation to prevent non-shirt images or inappropriate imagery.  
g) **Signal handshake protocols:** Not applicable.  
h) **Quality requirements:** Services available at least 95% of the time and less than 5 minutes to display the requested design.  
i) **Criticality of the application:** Recreational use by the user.  
j) **Safety and security considerations:** Avoidance of prompts with harmful content.  
k) **Physical/mental considerations:** Clear UI and instructions for easier use of the program.  

## 2. References
a) **Sample input/output formats:**  
   - **Input:** Descriptive text of a shirt design.  
   - **Output:** Various images related to the design described in the text.  

b) **Supporting/background information:** Use of AI tools to generate clothing and the growing trend of using AI for fashion.  

c) **Description of the problem to be solved:** Currently, users have many ideas for the type of clothing they want to wear daily, but market options may be too limited to meet their expectations, or they may be unable to create exactly what they want with existing customizable clothing services.  

d) **Special packaging instructions:** Code stored in a GitHub repository with proper management, implementation on a secure server, and limited use of AI image exportation based on the model used.  

