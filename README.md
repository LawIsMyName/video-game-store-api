
<p align="center">
    <img src="Images/logo.png" alt="Video Game Store" width="500">
</p>

## Overview

The Video Game Store API is a backend application I developed for my final capstone project. The application simulates an online video game store where users can browse products, manage their shopping carts, update their profiles, and place orders.

Throughout this project, I applied the knowledge and skills I developed during my application development training. My main focus was building a functional REST API while maintaining an organized code structure and ensuring that data is handled properly and securely.

## Getting Started

1. Clone the project from GitHub.
2. Open the project in IntelliJ IDEA.
3. Create the MySQL database using the provided database script.
4. Configure the database connection and required environment variables.
5. Allow Maven to install the required dependencies.
6. Run the Spring Boot application.
7. Use Insomnia to send requests to the API.

The API runs locally at:

`http://localhost:8080`

## Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* Spring Security
* JWT Authentication
* MySQL
* Maven
* Insomnia
* IntelliJ IDEA
* Git and GitHub

## Project Features

### User Authentication

* Register new user accounts
* Log in using existing credentials
* Authenticate users with JWT tokens
* Restrict access based on user roles
* Protect personal account information

### Category Management

* Retrieve available categories
* Retrieve specific categories
* Create new categories
* Update existing categories
* Delete categories with administrator permissions

### Product Management

* Retrieve available products
* Search and filter products
* Filter products by category and price
* Add new products
* Update existing products
* Delete products with administrator permissions

### Shopping Cart

* Retrieve the current user's shopping cart
* Add products to the cart
* Increase the quantity of existing products
* Update product quantities
* Calculate individual product totals and the overall cart total
* Clear the shopping cart

### User Profile

* Retrieve the current user's profile
* Update personal and shipping information
* Prevent users from modifying another user's profile
* Save profile information to the database

### Order Checkout

* Create orders using products from the shopping cart
* Retrieve shipping information from the user's profile
* Save individual order line items
* Store the product price at the time of purchase
* Prevent checkout when the shopping cart is empty
* Clear the shopping cart after successful checkout
* Use transactions to maintain database consistency

## Project Architecture

This application follows a layered architecture to keep responsibilities separated and make the code easier to understand, maintain, and expand.

### Controllers

Controllers handle incoming HTTP requests, identify authenticated users, and return the appropriate responses.

### Services

Services contain the business logic of the application. This includes shopping cart calculations, profile updates, product management, and order processing.

### Repositories

Repositories communicate with the MySQL database using Spring Data JPA.

### Models

Models represent the application's data, including users, products, categories, profiles, shopping carts, orders, and order line items.

### Security

The security layer handles user authentication, JWT tokens, protected endpoints, and access based on user roles.

## Testing
![img.png](img.png)

I used Insomnia to test the API endpoints throughout the development process. My testing process focused on verifying response status codes, authentication, database changes, and the functionality of each feature.

I also used MySQL Workbench to inspect database records and verify that information was being stored correctly.

## Challenges and Learning Experience

One of the biggest challenges during this project was understanding how different parts of the application communicate with each other. Implementing the shopping cart and checkout functionality helped me better understand how to work with multiple database tables, manage transactions, and reuse existing service methods.

I also gained a better understanding of Spring Security and how important it is to protect user information. Working through authentication errors and debugging different API endpoints helped strengthen my problem solving skills and gave me more confidence in backend development.

## Future Improvements

* Add order history for customers
* Implement product reviews and ratings
* Add a wishlist feature
* Improve inventory management
* Implement payment processing

## Screenshots
![HomeSS.png](Images/HomeSS.png)
![cartSS.png](Images/cartSS.png)