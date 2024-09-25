# High Level Analysis

# 1. Context Diagram
![Context Diagram](https://github.com/gcivil-nyu-org/wed-fall24-team5/blob/7-spike-create-a-detailed-use-case-diagram/system_design_docs/context_diagrams/context_diagram.jpg)

***

# 2. User Personas

## 2.1 Donor
A donor is an individual or organization that contributes surplus food or other items to the food donation platform. They are motivated by a desire to reduce food waste, support their community, and make a positive impact. Donors may range from individuals with extra food from events to businesses with surplus food from operations.

## 2.2 Recipient
A recipient is an individual or organization in need of food or other resources. They may be facing food insecurity, have limited income, or be part of a vulnerable population. Recipients use the platform to search for and access available donations, ensuring they have access to essential supplies.

***

# 3. Epics
## 3.1 User Registration and Management - Donor and Recipient
* As a new user (donor or recipient), I want to register an account so that I can start listing or receiving donations
* As a returning user (donor or recipient), I want to log in to my account with the correct credentials so that I can access the application securely
* As a user (donor or recipient), I want to manage my profile so that I can keep it updated with the most relevant information and customize my preferences

## 3.2 View and Send Messages - Donor and Recipient
* As a user (donor or recipient), I want to see a list of all messages I have received or previously sent, organized by sender and date, so that I can easily track my communication with others
* As a user (donor or recipient), I want to be able to send new messages to other users (donors or recipients), including text and attachments, so that I can communicate effectively about donations, reservations, or other relevant matters

## 3.3 Manage Donor Dashboard - Donor
* As a donor, I want to see a list of all the organizations I am affiliated with so that I can easily manage donations and contributions
* As a donor, I want to be able to create new organizations so that I can manage donations across different entities
* As a donor, I want to view a detailed dashboard for each organization I am part of so that I can see my donation listings, donation history, manage orders, and other relevant information

## 3.4 Manage Organization - Donor
* As an administrator of an organization I want to modify organization details so that other users can have up to date information about my organization and where to pick up food
* As an administrator of an organization I want to delete my organization so that If it stops donating, that it is no longer listed anywhere, and declutter my dashboard

## 3.5 Manage Donations - Donor
* As a donor of a specific organization I want to view all donations for each organiazations I work with so that I have full visibility to what is under my purview and do any changes if needed. 
* As a donor of a specific organization I want to add donations so that I can donate as much as possible in an easy format 
* As donor of a specific organization I want to modify donations so that my listing always reflects the most up to date information
* As donor of a specific organization I want to delete listings so that I prematurely remove listings that run out early or for any other reasons

## 3.6 Manage Donation Orders - Donor

The Donor can view all the orders the recipients place for their donations. The Donor can view the details of the orders such as recipient details, time of order, quantity etc.

* As a donor, I want to view all the orders of my organization so that I know the details of the order (who placed the order, time, quantity, etc)

## 3.7 Manage Recipient Dashboard - Recipient
* As a recipient, I want to see a real-time dashboard with statistics about available donations in my area, including the number of organizations offering donations, the total quantity of items available, and the total amount contributed, so that I can quickly assess the availability of food resources and make informed decisions about where to search.
* As a recipient, I want to view a list of all available donations within a specified radius so that I can easily find food options near me
* As a recipient, I want to be able to filter donations based on specific categories (e.g., groceries, cooked food) so that I can find the items I need
* As a recipient, I want to be able to search donations based on specific input (e.g. donation item name) so that I can find the items I need
* As a recipient, I want to be able to reserve a specific donation so that I can order and consume the item I am interested in

## 3.8 Manage User Reservations - Recipient

The user can manage his orders. The user can view, modify, and delete his current orders. The user can view, and rate and review his past orders

* As a recipient, I want to view my current orders that are still pending so that I know the details of all my current orders
* As a recipient, I want to view my past orders that are completed so that I know the details of the orders I have placed before
* As a recipient, I want to modify (change pickup time, quantity, etc) my current order so that I have the flexibility to change my current orders
* As a recipient, I want to delete my current order so that if I change my mind I don't have to pick up the order
* As a recipient, I want to rate my past orders so that I can share my overall experience of that order/restaurant/food
