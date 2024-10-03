# Business Analysis of User Roles

## Guest
- **Description**: A guest is a potential user who can access public pages to learn about the Fleet Assistant system.
- **Business Value**: Guests help generate interest in the system. By providing basic information, it serves as a conversion point to encourage registration.
- **Motivation**: Guests are potential fleet managers interested in fleet management tools but need more information before signing up.

## User (Fleet Manager)
- **Description**: A registered user (or fleet manager) manages their fleet, which includes adding vehicles, overseeing vehicle health, assigning drivers, and notifying drivers of necessary actions.
- **Business Value**: The user represents the core customer of the system. They are responsible for optimizing fleet management by using the platform's insights and tools.
- **Motivation**: Fleet managers need a streamlined way to track vehicles, schedule maintenance, and assign drivers to improve their fleet’s efficiency and reduce costs.

## Driver
- **Description**: Drivers are created by users and are responsible for operating assigned vehicles. They cannot register independently but can complete their registration via an invitation link.
- **Business Value**: Drivers are essential for fleet operations. By having access to vehicle status and maintenance requests, they ensure fleet reliability and timely reporting of issues.
- **Motivation**: Drivers help improve fleet operation by adhering to assigned tasks and responding to vehicle health notifications, enhancing the overall service quality.

---

# Technical Implementation of User Roles

## Guest
- **Access**: Can view public-facing pages with limited system interaction.
- **Authentication**: No authentication required.
- **Functionality**: View basic system information, promotional content, and FAQs.

## User (Fleet Manager)
- **Access**: 
  - Registered through email or OIDC 2.0 (Google login).
  - Can manage their fleet (add cars, view vehicle data, and manage drivers).
- **Authentication**: 
  - Registered via email or federated login (OIDC 2.0).
  - Credentials are securely stored and verified during login.
- **Functionality**:
  - Add, update, and view cars in their fleet.
  - Create drivers by entering information (including email) and sending an invitation.
  - Assign cars to drivers and notify them of upcoming maintenance.
  - Receive real-time notifications about the fleet’s health or driver-reported issues.
  
## Driver
- **Access**: 
  - Can only access the system after completing registration via an email invitation from the user.
- **Authentication**: 
  - Drivers complete their account creation by setting a password upon invitation.
  - They authenticate with this password during subsequent logins.
- **Functionality**: 
  - View assigned vehicles and receive notifications regarding their maintenance.
  - Can report issues with their assigned vehicles via the system.
  - Respond to user-assigned tasks related to vehicle maintenance or inspections.

---

# Summary
The Fleet Assistant Web System revolves around three core user roles: Guest, User, and Driver. Each role has specific business values and corresponding technical implementations that ensure the system's smooth operation. Users are responsible for managing their fleet, while drivers follow up on vehicle-related tasks. Guests, on the other hand, have minimal interaction but are essential for marketing and business growth.
