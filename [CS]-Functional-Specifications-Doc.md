<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Overview](#overview)
- [Functionality](#functionality)
  - [Home Page](#home-page)
  - [Product page](#product-page)
  - [Search page](#search-page)
  - [Shopping cart page](#shopping-cart-page)
  - [Payment page](#payment-page)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[TOC]

#Introduction#

The purpose of this document is to present the functional specifications of the “ultraShop” module that acts like an e-commerce system viewed in the perspective of the customer.
#Overview#

The e-commerce system focuses on creating ways for a customer to be able to purchase an item using online transactions. The application will access data stored in its database and provide an environment  for a process such as a payment transaction, history payment, etc. 
#Functionality#

![functionality.png](https://bitbucket.org/repo/rynr4n/images/2873511664-functionality.png)
## Home Page ##

The welcome page, a main page that contains a greeting message for all guests and users and a short description about the site and its contents. Also there will be mentioned the authors.

* Link to product page
* Link to search  page
* The offer of the day

##  Product page ##

The page contains a grid view of all the products that can be purchased by the user. The products are tagged whether as ”In stock” or “Out of stock” meaning that a product can be added to the shopping cart or not.

* View product details - the user can access the product presentation page
* Add product to shopping cart - the user can add a product that is "In stock" to the shopping cart
* Filter products by some criteria : the user can filter products by price, name or manufacturer name
* Sort products by some criteria : the user can sort ascendent or descendent bt price, name or manufacturer name
* Navigation through a category of products - the products are grouped in an hierarchical categories

## Search page ##

A page that gives you the posibility to find a product by name, price, category, feature, etc in all of the product database.

* Search -  search keyword and return resulting products
* View product details - the user can access the product presentation page
* Add product to shopping cart - the user can add a product that is "In stock" to the shopping cart
* Filter products by some criteria : the user can filter products by price, name or manufacturer name
* Sort products by some criteria : the user can sort ascendent or descendent bt price, name or manufacturer name
* Navigation through a category of products - the products are grouped in an hierarchical categories

## Shopping cart page ##

The shopping cart page will reveal the products the user has added to the shopping list, each product will contain the same description from the home page, with link to its description page and at the end of the list the total payment.

* View product details - the user can access the product presentation page
* Remove product from shopping cart - the user can remove a product from the shopping cart
* Type of delivery - the user can pick a transport(with or without extra payment depending on total payment) or a at door delivery
* Type of payment - the user can select a payment by credit card or in person
* Place order - the user places an order with the selected products

## Payment page ##

The payment page will contain fields that need to be completed by the user so that the transaction can  be made using a credit card.

* Validate fields - the input values must respect a credit card pattern
* Call bank service - the answer received from the credit card bank must be ok