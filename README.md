# Vahan Bazar - Two-Wheeler Marketplace Web App

## Problem Statement Chosen

The two-wheeler marketplace web app aims to streamline the process of buying, selling, and booking test rides for two-wheelers. However, there are currently gaps in the problem statement: missing user role definitions (buyers, sellers, dealers, admins), lack of authentication and access control, no payment integration, absence of notification systems, technical challenges in search/filtering, data consistency, image handling, comparison features, calculators, and security/scalability considerations.

## Detailed Proposal & Prototype Plan

### Solution Approach

1. **User Roles & Permissions**  
   Clearly define user roles (buyer, seller, dealer, admin) and implement Role-Based Access Control (RBAC) to manage features and data access.

2. **Authentication**
   - Secure login/signup with email/password and social OAuth.
   - Enforce strong password policies and session management.

3. **Payment Integration**
   - Integrate popular payment gateways (e.g., Razorpay, Stripe) for handling bookings, deposits, and refunds.
   - Support for transaction history and payment status tracking.

4. **Notification System**
   - Implement notifications via email, SMS, or push to update users on bookings, new launches, and sales activities.

5. **Efficient Search & Filtering**
   - Use indexed databases and caching strategies for fast search/filtering.
   - Flexible filters for price, brand, type, location, etc.

6. **Data Consistency**
   - Real-time syncing of inventories using websockets or polling to ensure up-to-date listings.

7. **Image Handling**
   - Store images in cloud storage with CDN support and automatic optimization for fast, reliable loading.

8. **Comparison Feature**
   - Build dynamic UI components allowing side-by-side comparisons of models.

9. **Calculators**
   - EMI and fuel cost calculators with accurate formulas and real-time input handling.

10. **Upcoming Launches**
    - Integrate external APIs or provide admin-managed data entry for latest launch information.

11. **Security & Compliance**
    - Protect user data with encryption, validation, and secure architecture.
    - Prevent fraud and comply with privacy laws (e.g., GDPR).

12. **Scalability & Responsiveness**
    - Modular backend services, optimized queries, and mobile-responsive UI.
    - Consider multi-language support for wider accessibility.

## Features to be Implemented

- User registration & authentication (email/password, OAuth)
- Different dashboards for buyers, sellers, dealers, admins
- Browse, filter, and search two-wheeler listings
- Book test rides and manage appointments
- Secure payments for bookings/sales
- Inventory management for sellers/dealers
- Side-by-side vehicle comparison
- EMI and fuel cost calculators
- Real-time notifications (email, SMS, push)
- Admin panel for launch updates and moderation
- Responsive and mobile-friendly design
- Multi-language support

## Tech Stack Used

- **Frontend:** React.js, Next.js, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (with indexing & caching)
- **Authentication:** Firebase Auth/OAuth or Auth0
- **Payments:** Razorpay/Stripe API
- **Cloud Storage:** AWS S3 or Cloudinary for images
- **Notifications:** Email (SendGrid), SMS (Twilio), Push (Firebase Cloud Messaging)
- **APIs:** For vehicle data, external launches (if available)
- **Deployment:** Vercel (https://vahan-bazar-zeta.vercel.app)

## Contribution Details of Each Team Member

| Name              | Role                | Contribution                                  |
|-------------------|---------------------|-----------------------------------------------|
| Shaik Shabana     | Team Leader, Frontend Developer | Led project, developed frontend architecture, implemented major user flows |
| Deepthi           | UI Designer         | Created Figma/mockups, designed user interface|
| Anjali            | Video Making        | Produced demo and promotional videos          |
| Sajidha           | PPT Preparation     | Prepared project presentation slides          |
| Pujitha           | GitHub Repository   | Managed repository, version control, documentation |

---

**Live Demo:** [vahan-bazar-zeta.vercel.app](https://vahan-bazar-zeta.vercel.app)

**Demo Video:** [Watch on Google Drive](https://drive.google.com/file/d/1f4fIZ22YyiOcwoe0vTsCkfO_s45r4nVh/view?usp=sharing)
