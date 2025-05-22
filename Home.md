# 🕊️ HopeConnect - Spring 2025

HopeConnect is a backend API system created to bring help and hope to orphaned children in Gaza after the war. Designed using Node.js and MySQL (via XAMPP), the project follows the MVC (Model-View-Controller) architecture to ensure a clean separation between data, logic, and routing. The system connects donors, sponsors, volunteers, and orphanages in one secure and efficient platform to make sure support is delivered with transparency and care.

![](https://github.com/zainahanini/HopeConnect/blob/main/wiki_images/write%20Hope%20Connect%2C%20make%20it%20cartoonish.jpg)

# 📘 Project Description
The main idea behind HopeConnect is simple: build a reliable and user-friendly backend that manages sponsorships, donations, volunteers, and real-time updates for orphans in need. From handling financial donations securely, to matching volunteers with orphanage needs, every feature in this system is designed to make meaningful support easy to offer and easy to track. Our goal is to provide a solid digital infrastructure to power compassion and action.

### 🔧 Technology and Architecture
We chose Node.js because it’s fast, scalable, and perfect for RESTful APIs. Combined with MySQL through XAMPP, it allows us to maintain strong relational data structure and consistency. By using the MVC pattern, we kept our codebase organized and maintainable, making it easy to build, test, and expand. The backend uses Sequelize ORM for database interactions, JWT for secure token-based authentication, and bcrypt for safely hashing user passwords.

### 👥 User Roles and Management

Users in HopeConnect can register with their email and password and are assigned roles like donor, sponsor, volunteer, orphanage staff,driver or admin. You can’t register as an admin directly, only existing admins have the power to promote others. Admins have access to sensitive parts of the system and can manage user accounts, delete or update users, and moderate content. Every user receives a secure token (JWT) upon login, which is required to access protected routes. This ensures that only authorized users can perform sensitive actions.

### 👶🏻 Orphan Profiles and Sponsorships

Each orphan in the system has a detailed profile that includes their name, age, health condition, education level, and a short biography. Sponsors can browse these profiles and choose to sponsor one or more children. Once a sponsorship is established, the sponsor receives regular updates about the child on email, including photos, progress reports, and health updates. These updates are uploaded by orphanage staff and admins, helping maintain a personal and meaningful connection between the sponsor and the child they support.


### 💰 Donations - Monetary and Physical
HopeConnect allows both financial and physical donations. For monetary donations, we’ve integrated Stripe to handle secure payments. A 5% processing fee is automatically calculated and shown to the user before they finalize the donation, so everything is transparent. Once the payment is complete, donors receive a confirmation email with a receipt.

For physical donations like food, clothing, or school supplies, donors enter their location during the donation process. The system uses the Google Distance Matrix API to find the nearest available delivery agent. Once a driver is assigned, the donor can track their donation in real-time, including its status, location, and estimated time of arrival.

### 🌍 Charity Projects
Donations in HopeConnect aren’t just random, they’re directed toward meaningful causes. We’ve connected our platform with the BetterPlace API so admins can fetch real charity projects and sync them into the system. This gives donors a list of trustworthy, up-to-date projects to support. After donating to a project, donors can leave a review based on their experience and impact. These reviews are shown to future donors, helping them decide where their money can do the most good.

### 🗣️ Messaging System
Communication is important, and HopeConnect supports safe, controlled messaging. Sponsors and other users can write messages to orphanage staff or directly to orphans. However, all messages go through an admin review process to ensure safety, privacy, and appropriateness. This allows interaction while still protecting vulnerable users from potential risks.

### 📰 News and Email Notifications
Admins can post news and announcements to keep users updated about important events including orphans in Gaza, campaigns, or system changes. This news section is available for everyone to read and acts as a bulletin board for the platform. We also integrated SendGrid to handle email notifications. Whether it's confirming a new registration, updating a sponsor about their orphan, or announcing an emergency, emails keep everyone in the loop.

### 🚨 Emergency Campaigns
Sometimes urgent needs arise, and HopeConnect is ready for that. Admins can launch emergency campaigns, for things like food shortages, medical crises, or war-related emergencies. These campaigns appear prominently in the system, and users receive email alerts encouraging them to donate. Progress on these campaigns is tracked and displayed so donors can see the real-time impact of their support.

### 💬 Reviews and Impact Messages
After donating to a project, users can leave a review to describe their experience and satisfaction. This helps build trust in the system and gives future donors helpful feedback. In addition, impact messages are sent to donors from staff or admins. These messages show how their donations made a difference, with details and photos that bring the impact to life.

### 🙋🏻‍♀️ Volunteer System
HopeConnect includes a full volunteer management system. Volunteers can register by creating a profile that includes their availability, contact information, and the type of services they can provide, like tutoring, healthcare, or event organizing. Orphanages can post requests when they need help, and volunteers can apply for these roles. A built-in matching system compares the volunteer’s skills and availability with the request, then suggests the best fit. Final approval is handled by the admin to ensure quality and safety.

### 🏠 Orphanage Registration
Orphanages can register into the system, but before they’re allowed to post updates or request volunteers, they must be evaluated and approved by an admin. This step is critical to keeping the platform trustworthy and secure for all users.

### 🔐 Security & Permissions
We’ve taken data privacy seriously. Passwords are never stored in plain text, they’re hashed with bcrypt. All critical routes are protected with JWT-based authentication, and each route checks that the user has the proper role to access it. Sensitive features like user management, project creation, and message approval are restricted to admins. All inputs are validated, and error logging helps us monitor and debug issues effectively.

### **🧪 Testing and Version Control**
We used Git for version control, creating feature branches and using pull requests for safe merging and collaboration. Testing was done using Postman, manual walkthroughs, and unit tests to ensure that each route and feature behaves as expected.

#🌐 External API Integrations
The project integrates multiple external APIs to enhance functionality and improve the user experience. Stripe is used to securely handle online donations and payment processing. GNews provides real-time news articles relevant to gaza orphans, helping users stay informed. Betterplace enables synchronization with verified charity projects and external fundraising efforts. EmailJS automates email notifications for donors and administrators without requiring a dedicated backend email server. Google Maps API is used for calculating distances between donors and delivery agents to support efficient, location-based delivery assignments.

# 👩🏻‍💻 Why did we use Node.js?  
We chose Node.js as the backend technology for HopeConnect because it’s fast, efficient, and ideal for building modern web platforms that serve a lot of users at once , just like ours!

Here’s why Node.js was the perfect match:
* Great with real-time features: Node.js can handle many requests at the same time without slowing down. That’s exactly what we need for features like real-time orphan updates, donation tracking, and volunteer coordination.
* Runs super fast: It’s built on Google’s V8 engine, which makes it really quick at processing code. This helps keep the platform smooth and responsive, even when a lot of users are active at once.
* Same language everywhere: Since Node.js uses JavaScript, and so do most front-end tools, we get to use the same language on both the front and back ends. That makes development easier, faster, and more collaborative.
* So many helpful tools: Thanks to npm, Node.js gives us access to thousands of ready-to-use packages, like tools for sending emails, handling payments, and making API calls. This saved us a lot of time and effort.
* Easy to grow with: HopeConnect is designed to grow, more users, more orphanages, more impact. Node.js scales really well, so it can grow with us without performance issues.
* Ready for the future: Even though we use standard REST APIs now, Node.js also supports real-time tools like WebSockets. That means we can easily add live chat, instant alerts, or notifications later on.
* Big and helpful community: Node.js has a huge community of developers, which means tons of support, resources, and best practices, all of which helped us build HopeConnect faster and better.
 In short, Node.js gave us the speed, flexibility, and power we needed to build a platform that’s not just functional, but ready to make a real difference.

# 📁 Project Structure 
![](https://github.com/zainahanini/HopeConnect/blob/main/wiki_images/cdcd.png)

HopeConnect follows a well-organized folder structure based on the MVC (Model-View-Controller) pattern. Each folder has a clear responsibility, which helps keep the code clean, maintainable, and scalable.
Here’s what each part of the project does:
### app.js
The main entry point of the application. It sets up the Express server, connects the middleware, loads routes, and starts the app. It’s basically the heart of the backend.
### .env
This file stores secret environment variables like database credentials, API keys (Stripe, SendGrid), and configuration values. It’s kept out of version control to protect sensitive information.
### controllers/
Contains the core logic for handling incoming requests. When someone interacts with an endpoint (like creating a donation or updating an orphan profile), the relevant controller manages the request and response.
### models/
Holds all Sequelize models that represent tables in the database—such as User, Orphan, Donation, or Volunteer. These files define the structure and relationships of the app's data.
### routes/
Defines the API endpoints and maps them to controller functions. For example, a donationRoutes.js file might handle paths like /donate, /donation/:id, etc. This is where you decide “what happens on what URL.”
### .gitignore
Lists files and folders that Git should ignore—like node_modules/ and .env—to keep the repository clean.
### config/db.js
Handles the database connection using Sequelize. This is where the app connects to your MySQL database hosted via XAMPP.
### services/
Contains reusable helper functions. For example:
* sendEmail.js: Sends emails through SendGrid (for confirmations, updates, alerts).
* agentAssignment.js: Assigns the nearest delivery agent for a physical donation using the Google Distance Matrix API.
### middleware/
Holds custom middleware functions that run before controllers. Currently includes:
* authentication.js: Verifies JWT tokens and checks if the user is logged in.
* isAdmin.js: Ensures only admins can access certain routes.
Middleware helps enforce security and permissions throughout the app.
### package.json & package-lock.json
These files define project metadata, dependencies, and scripts. They help manage and lock package versions so the app runs consistently across different environments.


# 🌟 API Documentation
The API is fully documented using Postman. Once the backend server is running, you can access the documentation by navigating to the [API documentation URL](https://documenter.getpostman.com/view/44779007/2sB2qaiMHF). It provides comprehensive details on all available endpoints, including request parameters, response formats, and example requests and responses.

#  🪢 UML Diagram
![](https://github.com/zainahanini/HopeConnect/blob/main/wiki_images/Screenshot_2025-05-22_010015.png)


