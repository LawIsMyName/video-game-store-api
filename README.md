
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

## Interesting Code

One of the most interesting parts of this project was creating the checkout functionality. This method brings together the shopping cart, user profile, and order services to complete a purchase.

```java
@Transactional
public Order checkout(int userId) {
    ShoppingCart cart = shoppingCartService.getByUserId(userId);

    if (cart.getItems().isEmpty()) {
        throw new EmptyCartException("Cannot checkout with an empty shopping cart.");
    }

    Profile profile = profileService.getByUserId(userId);

    Order order = new Order();

    order.setUserId(userId);
    order.setDate(LocalDateTime.now());
    order.setAddress(profile.getAddress());
    order.setCity(profile.getCity());
    order.setState(profile.getState());
    order.setZip(profile.getZip());
    order.setShippingAmount(BigDecimal.ZERO);

    Order savedOrder = orderRepository.save(order);

    for (ShoppingCartItem cartItem : cart.getItems().values()) {
        OrderLineItem lineItem = new OrderLineItem();

        lineItem.setOrderId(savedOrder.getOrderId());
        lineItem.setProductId(cartItem.getProductId());
        lineItem.setSalesPrice(cartItem.getProduct().getPrice());
        lineItem.setQuantity(cartItem.getQuantity());
        lineItem.setDiscount(BigDecimal.ZERO);

        orderLineItemRepository.save(lineItem);
    }

    shoppingCartService.clearCart(userId);

    return savedOrder;
}
```

What I found interesting about this method was how everything came together. Instead of having the user provide all their information again, the application retrieves their existing profile and shopping cart to create an order.

The use of `@Transactional` was especially interesting because it allows the database operations to work together as a single transaction. If an error causes the transaction to roll back, it prevents incomplete orders from being saved.

This part of the project helped me better understand how services communicate with each other, how database relationships work, and why maintaining data consistency is important in backend development.

## Testing
![img.png](Images/img.png)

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