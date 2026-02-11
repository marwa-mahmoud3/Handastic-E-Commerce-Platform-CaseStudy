# 🎨 Handastic - Handicrafts Multi-Vendor Platform Case Study

A specialized Full-stack e-commerce marketplace built with Angular and ASP.NET Core. Handastic connects talented artisans (Vendors) with customers, featuring a complete vendor lifecycle from application to sales, along with a robust customer experience. Developed as a graduation project at ITI (2021).

---

## 📌 Project Overview

Handastic is more than just an online store; it’s a ecosystem for handmade products. It addresses the unique needs of the handicrafts market by providing a secure platform where vendors can apply to sell their work, and customers can discover unique, high-quality items. The project demonstrates a complex Multi-Vendor architecture with strict administrative oversight.

---

## 🚀 Key Features

### 🛒 Customer Experience

- Advanced Search & Filtering: Find unique pieces by category, price, or vendor with real-time results.

- Wishlist & Cart: Seamlessly save favorite items for later or manage the shopping cart with persistent data.

- Review & Rating System: Customers can leave feedback and ratings on products, ensuring community trust.

- Order Tracking: Complete flow from placing an order to monitoring its delivery status.

### 👨‍🎨 Vendor Lifecycle

- Vendor Application: A dedicated onboarding flow where artisans apply to join the platform.

- Vendor Dashboard: (Once approved) Vendors can manage their own inventory, track their sales, and view customer feedback.

- Product Management: Uploading unique handmade items with detailed descriptions and images.

### 🛡️ Admin Control (The Core)

- Vendor Approval Workflow: Admins review vendor applications based on specific criteria (Accept/Reject) to maintain platform quality.

- Inventory & Category Oversight: Managing the global catalog and ensuring all listings meet community standards.

- User & Role Management: Orchestrating permissions between Admins, Vendors, and Customers using JWT and Role-based authorization.

---

## 🛠️ Technology Stack

- Backend (Web API)
- Framework: ASP.NET Core Web API
- Architecture: Repository Pattern for clean data access.
- Security: JWT (JSON Web Tokens) for secure, stateless authentication across the multi-vendor roles.
- Database: SQL Server for complex relational data (Vendors, Products, Orders, Reviews).
- Frontend (SPA)
- Framework: Angular (v11/12)
- State Management: Reactive programming with RxJS for smooth filtering and search.
- Styling: Bootstrap for a responsive, artisan-friendly UI.
- Form Handling: Angular Reactive Forms for the complex Vendor Application and Checkout processes.

---

## 📸 Visual Journey & Screenshots
*(All screenshots are organized in the [/Gallery](https://github.com/marwa-mahmoud3/Handastic-E-Commerce-Platform-CaseStudy/tree/main/Gallery) folder)*

--- 

## 💡 Technical Excellence Demonstrated
- Multi-Role Authorization: Implemented a sophisticated RBAC (Role-Based Access Control) system. The platform behaves differently for a Guest, a Customer, a Pending Vendor, an Approved Vendor, and an Admin.

- Complex Business Logic: Designed the logic for the Vendor Approval System, ensuring that only authorized users can access the selling features, managed via custom middleware and Angular Guards.

- Performance Optimization: Lazy Loading: Angular modules are loaded on demand to speed up the initial marketplace load.

- Optimized Queries: EF Core queries designed to handle relational data (like reviews and vendor info) efficiently.

---

# 🔒 Intellectual Property & Source Code

The source code is kept in a **Private Repository** to protect the intellectual property. This README serves as a **Technical Case Study** to demonstrate:

- System architecture and design decisions
- SQL Server integration capabilities
- C# and WinForms development proficiency
- UI design and user experience skills
- Problem-solving approach and technical documentation

**For recruiters and potential collaborators:** If you would like to review the source code or discuss the technical implementation in detail, please contact me directly.

---

## 👤 About the Developer

**Name:** Marwa Mahmoud Mohamed

**Email:** [marwa.sw.eng@outlook.com](mailto:marwa.sw.eng@outlook.com)

**Connect with me:**

- LinkedIn: [marwa-mahmoud123](https://www.linkedin.com/in/marwa-mahmoud123)
- Portfolio: [marwa-mahmoud-sw-eng.vercel.app](https://marwa-mahmoud-sw-eng.vercel.app/)

---

## 📄 License

This project is for educational and portfolio purposes. All rights reserved.

---

## 🙏 Acknowledgments

Special thanks to the **Information Technology Institute (ITI)** for providing comprehensive training in software development and the opportunity to build this project during the 2021 program.

---
