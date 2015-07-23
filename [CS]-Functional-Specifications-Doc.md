- [Introduction](#introduction)
- [Overview](#overview)
- [Functionality](#functionality)
 - [Home Page](#home-page)
 - [Product page](#product-page)
 - [Order page](#order-page)
 - [Supplier page](#supplier-page)
 - [Stock page](#stock-page)
 - [Operator page](#operator-page)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Introduction#

The purpose of this document is to present the functional specifications of the “Supplier center” module that acts like a control panel design for online store operators use. 
#Overview#

The Supplier center system focuses on creating ways for a operator to be able to manage stock data of a supplier. The application will access data stored in its database and provide an control panel for handle and modify the informations.
#Functionality#

![functionality.png](https://bitbucket.org/repo/rynr4n/images/2873511664-functionality.png)
## Home Page ##

The welcome page, a main page that contains a greeting message for all guests and users and a short description about the site and its contents. Also there will be mentioned the authors.

* Link to product page
* Link to search  page
* The offer of the day

##  Product page ##

The page contains a grid view of all the products that can be purchased from a specific supplier.In the table is provided the name and price informations.Actions against a product:

* Add product - the operator can create a product for a specific supplier
* Delete product  - the operator can remove a product that will be permanently deleted from database.Also the stocks related to this product will be deleted.
* Edit products - the operator can modify the product name, price and supplier


##  Order page ##

The page contains a grid view of all the orders made.The table contains informations like product name, the amount, expected date, delivery date and the status.Actions against an order:

* Register order - the operator can make an order for a specific product
* Delete order  - the operator can remove a product that will be permanently deleted from database
* Edit order - the operator can modify the product, product amount, expected date and order status

##  Supplier page ##

The page contains a grid view of all the orders made.The table contains informations like product name, supplier details and email.Actions against a supplier:

* Add supplier - register a new supplier that will have its own products
* Delete supplier  - the operator can remove a supplier that will be set disabled in database.In this way the supplier will be removed from the table but we will maintain informations about him in database.The products and stocks related to this supplier will be permanently deleted from database.
* Edit supplier - the operator can modify the supplier name, details and email

## Stock page ##

The page contains a grid view of all stocks avaible.The table contains informations like supplier name, his product  name and amount.Actions against a stock:

* Add stock - register a new stock of products for a specific supplier.
* Delete stock  - the operator can remove a delete a stock.
* Edit stock - the operator can modify the supplier, the product and amount 

## Operator page ##
**Admin only**

The page contains a grid view of all operators.The table contains informations about name.

* Add operator - register a opperator.
* Delete operator - remove the operator from the grid view and database.