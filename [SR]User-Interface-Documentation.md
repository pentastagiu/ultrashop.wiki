!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Overview](#overview)
- [Primary views](#primary-views)
    - [Header](#header)
    - [Content](#content)
    - [Footer](#footer)
- [Secondary views](#secondary-views)
  - [Log in](#log-in)
  - [Bad credentials](#bad-credentials)
  - [Orders](#orders)
  - [Products](#products)
  - [Supplies](#supplies)
  - [Filters](#filters)
    - [Orders filters](#orders-filters)
    - [Products filters](#products-filters)
    - [Supplies filters](#supplies-filters)
  - [Controls](#controls)
    - [Orders controls](#orders-controls)
      - [Add product series](#add-product-series)
      - [Send Documents](#send-documents)
      - [Cancel order](#cancel-order)
    - [Supplies controls](#supplies-controls)
      - [Add products to stock](#add-products-to-stock)
- [Internationalization](#internationalization)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
# Overview
* This document describes the Java Server Faces services and the rendered views provided by the application showroom.

# Primary views
### Header
![header.png](https://bitbucket.org/repo/M6bpA9/images/3494148061-header.png)

* The header contains as elements a menu bar which contains links to different views and a set of icon flags to change the language : Romanian, English and French 

* The menu view contains a list of commandLinks  that loads the selected page. When an element from the menu is selected the content view is updated with the chosen page. This is done using a method from the orders or products ManagedBean.


### Content
* This view is rendered by the menu  and it is populated with data.

### Footer
![footer.png](https://bitbucket.org/repo/M6bpA9/images/3914572467-footer.png)

* The footer contains contact details

# Secondary views

## Log in
![login.png](https://bitbucket.org/repo/M6bpA9/images/501457888-login.png)

* The content view for log in

## Bad credentials
![badCreditial.png](https://bitbucket.org/repo/M6bpA9/images/2943423972-badCreditial.png)

* The content view for bad creditials

## Orders
![orderTable.png](https://bitbucket.org/repo/M6bpA9/images/2313957364-orderTable.png)

* The content view is updated with data fetched from a data table from the "orders.xhtml" page

## Products
![productTable.png](https://bitbucket.org/repo/M6bpA9/images/2836155236-productTable.png)

* The content view is updated with data fetched from a data table from the "products.xhtml" page

## Supplies
![supplyTable.png](https://bitbucket.org/repo/M6bpA9/images/1155919998-supplyTable.png)

* The content view is updated with data fetched from a data table from the "supplies.xhtml" page

## Filters
### Orders filters
![orderFilter.png](https://bitbucket.org/repo/M6bpA9/images/333840591-orderFilter.png)

* Filter fields allows you to filter the table after several criteria like id customer, date range, quantum range and status.

### Products filters
![productFilter.png](https://bitbucket.org/repo/M6bpA9/images/1317666479-productFilter.png)

* Filter fields allows you to filter the table after several criteria like product name and price range.

### Supplies filters
![supplyFilter.png](https://bitbucket.org/repo/M6bpA9/images/819994984-supplyFilter.png)

* Filter fields allows you to filter the table after several criteria like product name and stock range.

## Controls
### Orders controls
#### Add product series
![orderControlsUpdate.png](https://bitbucket.org/repo/M6bpA9/images/2420457280-orderControlsUpdate.png)

* When using this control, a modal dialog is open, it contains the product name and a input text which will be completed with product serial number.
* When you press the update button, the corresponding product serial will be updated.

![productSeries.png](https://bitbucket.org/repo/M6bpA9/images/1720859523-productSeries.png)

#### Send Documents
![orderControlsSendMail.png](https://bitbucket.org/repo/M6bpA9/images/884680806-orderControlsSendMail.png)

* When using this control, a mail with bill document and warranty document is sent to the customer that has that order.

#### Cancel order
![orderControlsCancel.png](https://bitbucket.org/repo/M6bpA9/images/2664303398-orderControlsCancel.png)

* When using this control, the correct order is canceled and each product from that order, is placed in the corresponding stock products.

### Supplies controls
####  Add products to stock
![supplyControls.png](https://bitbucket.org/repo/M6bpA9/images/2721588999-supplyControls.png)

* When using this control, a modal dialog is open, it contains a input text which will be completed with a stock number.
* When you press the add button, the corresponding stock products will be updated.

![productStock.png](https://bitbucket.org/repo/M6bpA9/images/284020514-productStock.png)

# Internationalization
![internationalization.png](https://bitbucket.org/repo/M6bpA9/images/4214842216-internationalization.png)

* Internationalization  is provided by the application through a managedBean "LocaleBean" that has a property that sets the current locale and a resource bundle defined in the "faces-config.xml file":

```
<application>
	<locale-config>
		<default-locale>en</default-locale>
		<supported-locale>en</supported-locale>
		<supported-locale>fr</supported-locale>
		<supported-locale>ro</supported-locale>
	</locale-config>
	<resource-bundle>
		<base-name>bundle.messages</base-name>
		<var>message</var>
	</resource-bundle>
</application>
```	

* The property file is based in the bundle folder, under the name "messages[_en|fr|ro].properties". This file contains a map of labels, tag names and other strings that require translation : 

```
order=Orders
product=Products
supplies=Supplies
id=Id
customerId=Customer Id
date=Date
quantum=Quantum
status=Order Status
actions=Actions
product-id=Product Code
product-name=Product Name
product-price=Product Price
product-stock=Product Stock
link=Visit us on our web page
changeStatusButton=Change current status of this order
addProductSeries=Add product series
update=Update
cancel=Cancel
sendDocumentButton=Send document to customer
cancelOrderButton=Cancel order
chooseStatus=Choose Status
filter=Filter
addQuantityButton=Add quantity
productDetailButton=Product details
addDialogHeader=Add
quantity=Quantity
WAITING_ARRIVAL=Waiting arrival
ARRIVED=Arrived
READY=Ready for pickup
CANCELED=Canceled
feature=Feature
value=Value
description=Description
searchWord=Search
login=Log in
logout=Log out
hello=Hello
newTry=Try Again
incorrect=Incorrect credentials
```

