<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Overview](#overview)
- [Requirements](#requirements)
  - [Payment](#payment)
  - [Scan products (barcode)](#scan-products-barcode)
  - [Cash drawer](#cash-drawer)
  - [Daily/Session balance](#dailysession-balance)
  - [Receipt printer](#receipt-printer)
  - [Validate discount](#validate-discount)
  - [Manage Orders](#manage-orders)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Introduction#

The purpose of this document is to present the functionality and requirements for a Point of Sale system (POS) for Showroom.
#Overview#

The Showroom point of sale (POS) is a software which provides a business with a cash register system. Use this cash register software to store product information and speed up the checkout process for your customers.

#Requirements#

## Payment ##

 Once products have been added to the shopping cart, select either Cash or Credit as the payment option to proceed to checkout.
* Cash - for customers paying by cash or check, simply enter the amount received.
* Card - card based payments are just as common as cash today so every POS system needs a means to quickly read credit/debit cards to process them.

## Scan products (barcode) ##

 Scanners are a crucial part of many POS systems to quickly enter items and speed up the check-out process. The standard laser scanner will read all the UPC codes on products but with the expanding need for age verification, couponing, and loyalty card scanning.

## Cash drawer ##

The cash drawer is the simplest component to any POS system but having a secure place to keep cash, checks, and credit card receipts throughout the sales day is essential.

## Daily/Session balance  ##

Track employee attendance and sales easily by them simply logging-on to a terminal. All this information can be reported on or exported to accounting software for payroll processing.

## Receipt printer ##

Every transaction ends with a receipt for the customer. Having a printer go down is one of the most crippling things to any POS system. Making sure you have a receipt printer that'll support your print volume and is easy to use is essential. 

## Validate discount ##

The laser scanner will read the code from discount card and will apply the specified percent of discount to the product price and the finale price will be recalculate.

## Manage Orders ##
 
 Actions against an order:
* Register order - the operator can make an order for a costumer
* Cancel order  - the operator can remove a product from order list.
* Edit order - the operator can modify the product, product amount, expected date and order status.
