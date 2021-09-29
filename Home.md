# Welcome to Bulldog Auction House. The sections below details the scope of the project, features of the software, and all related items such as diagrams


# 1. Introduction
## 1.1. Team Members

Team Members:
* Daniel Adam (Team lead) 
* Gurleen Kaur
* Brian Irineo
* Francisco Ochoa
* Whitney Brummet
## 1.2 Purpose
The Bulldog Auction House is a place where students can sell and buy their school supplies. Students can bid on the items that are available on the website. The purpose of this website is to create a platform that allows students to easily find school supplies at a better price and also get rid of the items that they no longer need. They can sell books, lab supplies, old furniture, etc. 

## 1.3 Scope
This website is mainly designed for college students and the students that are 
graduating. We will provide a website where only authorized students can access the products and only authorized students can sell their product. Students will have access to a rating system, where they can rate their experience with the seller and the seller can rate their experience with the buyer, which will eventually help determine bad accounts. It will be a way to remove bad accounts from the website. If their average is less than a determined value, then their account will automatically be removed.  

## 1.4 Key Terms
* Verified user: person who will verify their identity using their email. 
* Authorized user: person who acts as an administrator - they can suspend accounts, cancel auctions, etc. 
* Rating system: users can rate their experience with the buyer and seller.
* Auction system: method in which users post their products and buyers bid money on them

# 2. Description

## 2.1 Product Components

### 2.1.1 The Client
The website will act as the client for this project. The client will allow users to log in / create an account to access the website. Once a user is logged in, they will be able to upload items for auction or place bid on items.

### 2.1.2 The Server
The server will handle requests from the user and connect the client to the database i.e.(Login system, Registration, Listings).

### 2.1.3 The Database
User data and current auction listings will be stored in the database. User data that would need to be stored into the database would be: username, password, email, auction listings, and purchase history.

# 3. Requirements / Features
## 3.1 Front Page When Not Logged In
### 3.1.1 Profile Button/Sign In Link
* Description: Users are directed to a user login or signup screen
* Dependency: 3.3

### 3.1.2 Product Browsing
* Description: Products currently on auction will be displayed in some view (itemized or listing).
* Dependency: N/A

### 3.1.3 Product Browsing Filters
* Description:  This will give the user the option to narrow down their search by applying filters like price, college, category, rating and delivery methods.
* Dependency: 3.1.2

### 3.1.4 Help Page Link
* Description: Users will be redirected to this page. It will have most frequently asked questions and how to use the website. This will also have the description of return policy and disclosure policies
* Dependency: 3.7

## 3.2 Front Page when logged in
### 3.2.1 Profile Button/Sign in Link
* Description: this will show the logged user’s profile picture or avatar. 
* Dependency: 3.3.1

### 3.2.2 Create Product Listing Button
* Description: This will be an option to create an auction listing for a product with all the necessary information.
* Dependency: 3.3, 3.2
### 3.2.3 Product Browsing
* Description: Users can browse the products available on the website by the name. 
* Dependency: 3.2.2

### 3.2.4 Product Browsing Filters
* Description:  See 3.1.3

## 3.3 Sign In Center
### 3.3.1 Sign in
* Description: Users are prompted to sign in to their accounts 
* Dependency: 3.3.2

### 3.3.2 Create an account
* Description: Option to create an account (user name, password, etc.).
* Dependency: 3.1.1

### 3.3.3 Forgot Password? (proposed)
* Description: A user’s forgotten a password, they can request to reset their password if they know their email. Email will be sent for password reset instructions
* Dependency: 3.1.1

## 3.4 Profile Page
### 3.4.1 Profile/Personal Information
* Description: This will allow users to customize usernames, update contact information, and change profile pictures/avatars
* Dependency: 3.3
### 3.4.2 Current bids / listings
* Description: This will show the user’s current bids or auction listings.
* Dependency: 3.6

## 3.5 Seller’s Page/Posting a Product
* Description: This page will allow a seller to upload images of their products, a product description, tags (filter purposes), and bid descriptions (length of bid time and starting bid)
* Dependency: 3.2.2


## 3.6 Product Page (buyer and seller)
### 3.6.1 Product information
* Description: Shows product information (description, picture, seller ratings)
* Dependency: 3.6
### 3.6.2 Bid on item (buyer only)
* Description: Give the buyer an option to bid on the item.
* Dependency: 3.3
### 3.6.3 Accept bid (seller only)
* Description: Allow the seller to accept the bid and close the listing.
* Dependency: 3.3
### 3.6.4 Edit listing (seller only):
* Description: Allow the seller to edit the product information or close the bid
* Dependency: 3.3

## 3.7 Help Page
### 3.7.1 FAQ
* Description: Frequently asked questions from buyers/sellers
* Dependency: N/A
### 3.7.2 Disclosure Information
* Description: Contains licensing information
* Dependency: N/A
### 3.7.3 Return Policy
* Description: Guidelines for returns and what constitutes a return
* Dependency: N/A
### 3.7.4 Website/Company Information
* Description: All contact information concerning website
* Dependency: N/A

## 3.8 Create an account page
* Description: This page allows new users to sign up for the website. They will be required to provide a name, their email address, password, re-enter password. The password will have several requirements such as: 8 minimum characters, 1 uppercase character, 2 lower case characters, 1 special character, and 1 number. All fields will be required. 
* Dependency: N/A


# 4. Prioritization

1. Database
2. Landing/home page
3. Login page
4. Bidding system
5. Profile System

# 5. Diagrams

* TODO: Use-case diagram
* TODO: Database structure 
* TODO: Client, database, server relationship