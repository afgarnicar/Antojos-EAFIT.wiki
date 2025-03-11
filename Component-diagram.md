# Diagram


![diagrama de componentes drawio](https://github.com/user-attachments/assets/01b971ee-6fc0-4eec-bd06-10075e26c611)


## 1. Authentication Module

Purpose: Manages user registration and access control using university email or ID
Functions:

User registration with university credentials (FR1)
Account management and authentication
Login process and session management (UR2)


Dependencies: Connects to Database for credential verification
Technical Details: Uses OAuth or JWT-based authentication as described in EI1

## 2. Marketplace Module

Purpose: Core module for product listings and search functionality
Functions:

Product categorization (FR3)
Search filters for products (FR4)
Product listing management
Displays vendor status indicator (FR6)


Dependencies: Requires Authentication for user validation, Database for product data, and Cloud Storage for images
Technical Details: Implements the Marketplace API (EI2) with high-accuracy filtering

## 3. Notification System

Purpose: Sends updates, alerts, and messages to users
Functions:

Order updates
Chat alerts
Promotional messaging


Dependencies: Connects to Database for user preferences and notification settings
Technical Details: Implements the Notification System API (EI3) with real-time or scheduled delivery

## 4. Chat System

Purpose: Enables direct communication between buyers and sellers
Functions:

Real-time messaging
Message history storage
Quick response options


Dependencies: Requires Authentication for user validation and Database for message storage
Technical Details: Provides instant message delivery (PR5) with 1-second performance requirements

## 5. Profile Management

Purpose: Manages entrepreneur business profiles
Functions:

Business location and schedule management (FR2)
Vendor status indicator management (FR6)
Profile customization


Dependencies: Requires Authentication for user validation, Database for profile data, and Cloud Storage for profile images
Technical Details: Stores business name, category, description, location, and hours (LDR6)

## 6. Recommendation System

Purpose: Generates personalized product suggestions
Functions:

Analyzes user purchase history
Creates personalized recommendations (FR5, UR3)
Suggests relevant products


Dependencies: Connects to Database for user history and product data
Technical Details: Generates recommendations within 3 seconds (PR1)

## 7. Database

Purpose: Provides persistent storage for all application data
Functions:

Stores user profiles (LDR1)
Manages product listings (LDR2)
Archives chat messages (LDR4)
Maintains ratings and reviews (LDR5)


Dependencies: Core component that other modules depend on
Technical Details: Must support real-time synchronization (DC2) with quick response times

## 8. Cloud Storage

Purpose: Manages media and file storage
Functions:

Stores product images
Manages transaction receipts
Archives business documents


Dependencies: Used by multiple modules for file storage needs
Technical Details: Implements Cloud Storage Integration (EI4) with secure, scalable storage