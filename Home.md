Welcome to the P1---tiendaPRO777 wiki!

# 1. Introduction
This document presents the Software Requirements Specification (SRS) for the development of a web platform for the sale and customization of clothing, mainly t-shirts and hoodies. The goal is to offer users an interactive experience where they can select a base product, customize it by uploading their own designs or with the help of an artificial intelligence system, preview the result, and complete the purchase online.

The system aims to unify in a single environment the product catalog, the customization module, the real-time preview, the shopping cart, and secure payment, ensuring accessibility, scalability, and ease of use for both customers and administrators.

## 1.1 Product Perspective
The system is an e-commerce web application with an advanced clothing customization module. Its relationship with other products and services includes:

### System Interfaces
- Connection with payment gateways (e.g., MercadoPago, yet to be defined).
- Integration with artificial intelligence APIs for design generation and preview.
- Communication with messaging systems (email or push notifications) to confirm orders and updates.

### User Interfaces
- Responsive web interface accessible from mobile and desktop devices.
- Interactive graphic tool for clothing customization.

### Hardware Interfaces
- Web server and database hosted on cloud infrastructure.
- Client devices with a modern web browser and internet connection.

### Software Interfaces
- Integration with relational databases (MySQL).
- Use of web frameworks (Django) and JavaScript libraries for the customization editor.

### Communication Interfaces
- Secure connections via HTTPS.
- Consumption of REST APIs for AI functionality and external services.

### Memory and Operations
- Optimization to handle multiple concurrent requests.
- Cloud storage for images and custom designs.

### Site Adaptation Requirements
- Regional configuration for language, currency, and local payment methods (Colombia).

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



1.1 Product Perspective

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