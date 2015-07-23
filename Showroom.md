<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Overview](#overview)
  - [Authentication](#authentication)
  - [Resources](#resources)
    - [Product](#product)
      - [Get products](#get-products)
      - [Get product by id](#get-product-by-id)
      - [Get total number of products](#get-total-number-of-products)
      - [Get all products between two values](#get-all-products-between-two-values)
      - [Get stock by product id](#get-stock-by-product-id)
      - [Create new product](#create-new-product)
      - [Modify existing product](#modify-existing-product)
    - [Orders](#orders)
      - [Get orders](#get-orders)
      - [Get total number of orders](#get-total-number-of-orders)
      - [Get all orders  between two values](#get-all-orders--between-two-values)
      - [Get order by id](#get-order-by-id)
      - [Send mail to customer](#send-mail-to-customer)
      - [Cancel order](#cancel-order)
      - [Set status to ready status for order](#set-status-to-ready-status-for-order)
      - [Set status to delivered  for order](#set-status-to-delivered--for-order)
      - [Retrieves delivery stock](#retrieves-delivery-stock)
      - [Register order](#register-order)
    - [Features](#features)
      - [Get features by product id](#get-features-by-product-id)
      - [Create new feature for a product](#create-new-feature-for-a-product)
      - [Modify a feature for a product](#modify-a-feature-for-a-product)
    - [Description](#description)
      - [Get product description by product id](#get-product-description-by-product-id)
      - [Create description for a product](#create-description-for-a-product)
      - [Modify a description for a product](#modify-a-description-for-a-product)
    - [Feature description](#feature-description)
      - [Get feature descriptions by product id](#get-feature-descriptions-by-product-id)
      - [Create new feature description for a product](#create-new-feature-description-for-a-product)
      - [Modify a feature description for a product](#modify-a-feature-description-for-a-product)
  - [Users](#users)
    - [Register user](#register-user)
    - [Register user for web service](#register-user-for-web-service)
    - [Authenticate user for web service](#authenticate-user-for-web-service)
  - [Internationalization](#internationalization)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
# Overview #
This document describes the REST services and resources provided by the application showroom.
## Authentication ##
* In order to use any of the resource services, a consumer must have a token. To have a token, the consumer must use a service that generates that token. For information on how to register a user and get a token , use the following links:
* [Register user for web service](https://github.com/pentastagiu/ultrashop/wiki/Showroom#markdown-header-register-user-for-web-service) 
* * [Authenticate user for web service](https://bitbucket.org/cozma_andrei/showroomproject/wiki/Rest%20API%20Documentation#markdown-header-authenticate-user-for-web-service) 

## Resources ##
### Product ###

#### Get products ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products
* Method: GET 
* Description: Get all products from products list 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<list>
    <product>
        <id>702</id>
        <name>Boxe Genius</name>
        <price>290.0</price>
        <timeStamp>
            <nanos>813000000</nanos>
        </timeStamp>
    </product>
    ...
</list>
```
* Sample call: 
[<address>/showroom/resources/products](<address>/showroom/resources/products)

#### Get product by id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/{id} 
* Method: GET 
* Description: Get product information from product list by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<product>
    <id>1</id>
    <name>TV</name>
    <price>3600.0</price>
    <timeStamp>
        <nanos>813000000</nanos>
    </timeStamp>
</product>
```
* Sample call:
[<address>/showroom/ws/resources/products/1](<address>/showroom/ws/resources/products/1)

#### Get total number of products ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/total
* Method: GET 
* Description: Get number of products from products list 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
5
```
* Sample call: 
[<address>/showroom/resources/products/total](<address>/showroom/resources/products/total)

#### Get all products between two values ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/{offset}/{limit}
* Method: GET
* Description: Get all products between two values
* URL params:
* * Required: offset= [integer]
* * Required: limit= [integer]
* * Example: offset= 1
* * Example: limit= 10
* Header params:
* * Authorization = token
* Response example: 
* * Content:
```
<list>
    <product>
        <id>702</id>
        <name>Boxe Genius</name>
        <price>290.0</price>
        <timeStamp>
            <nanos>813000000</nanos>
        </timeStamp>
    </product>
    ...
</list>
```
* Sample call: 
[<address>showroom/ws/resources/products/1/10](<address>showroom/ws/resources/products/1/10)

#### Get stock by product id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/productstock/{id}
* Method: GET
* Description: Get product stock from product list by id
* URL params:
* * Required: id = [integer]
* * Example: id = 1
* Header params:
* * Authorization = token
* Response example: 
* * Content:
```
<availabilityStock>
    <id>1</id>
    <product>
        <id>1</id>
        <name>TV</name>
        <price>3600.0</price>
        <timeStamp>
            <nanos>813000000</nanos>
        </timeStamp>
    </product>
    <stock>33</stock>
</availabilityStock>
```
* Sample call: 
[<address>showroom/ws/resources/products/productstock/1](<address>showroom/ws/resources/products/productstock/1)

#### Create new product  ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products
* Method: PUT
* Description: Create a new product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<product>
  <name>Laptop Dell</name>
  <price>2550</price>
</product>
```

* Response example: 
* * Content:
```
<product>
    <id>8655</id>
    <name>Laptop Dell</name>
    <price>2550.0</price>
    <timeStamp>
        <nanos>888000000</nanos>
    </timeStamp>
</product>
```
* Sample call: 
[<address>showroom/ws/resources/products](<address>showroom/ws/resources/products)

#### Modify existing product  ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products
* Method: POST
* Description:Modify data of an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<product>
  <id>702</id>
  <price>1999</price>
</product>
```

* Response example: 
* * Content:
```
<product>
    <id> 702 </id>
    <name>Laptop Dell</name>
    <price>1999</price>
    <timeStamp>
        <nanos>813000000</nanos>
    </timeStamp>
</product>
```
* Sample call: 
[<address>showroom/ws/resources/products](<address>showroom/ws/resources/products)

### Orders###

#### Get orders ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders
* Method: GET 
* Description: Get all orders from the orders list. 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<orders>
    <order>
        <id>51</id>
        <oDate>Fri Dec 21 00:00:00 EET 2012</oDate>
        <quantum>2402.0</quantum>
        <customer>
            <customerId>1</customerId>
        </customer>
        <status>WAITING_ARRIVAL</status>
    </order>
   ...
    <order>
        <id>252</id>
        <oDate>Tue Nov 25 00:00:00 EET 2014</orderDate>
        <quantum>2.5</quantum>
          <customer>
            <customerId>1</customerId>
        </customer>
        <status>WAITING_ARRIVAL</status>
    </order>
</orders>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders](<address>/showroom/ws/resources/orders)

#### Get total number of orders ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/total
* Method: GET 
* Description: Get total number of orders
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
5
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/total](<address>/showroom/ws/resources/orders/total)

#### Get all orders  between two values ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/{offset}/{limit}
* Method: GET 
* Description: Get all orders  between two values
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<orders>
    <order>
        <id>51</id>
        <oDate>Fri Dec 21 00:00:00 EET 2012</oDate>
        <quantum>2402.0</quantum>
        <customer>
            <customerId>1</customerId>
        </customer>
        <status>WAITING_ARRIVAL</status>
    </order>
   ...
    <order>
        <id>252</id>
        <oDate>Tue Nov 25 00:00:00 EET 2014</orderDate>
        <quantum>2.5</quantum>
          <customer>
            <customerId>1</customerId>
        </customer>
        <status>WAITING_ARRIVAL</status>
    </order>
</orders>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/{offset}/{limit}](<address>/showroom/ws/resources/orders/{offset}/{limit})

#### Get order by id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/{id} 
* Method: GET 
* Description: Get information from the orders list for an order with the given id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 51 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<order>
    <customer>
        <email>user@yahoo.com</email>
        <id>1</id>
        <name>User Name</name>
    </customer>
    <id>51</id>
    <products>
        <id>1</id>
        <name>Baterii Toshiba</name>
        <price>2.5</price>
    </products>
    <products>
        <id>2</id>
        <name>Laptop Dell</name>
        <price>2400.0</price>
    </products>
    <quantum>2402.0</quantum>
    <oDate>2012-12-21T00:00:00+02:00</oDate>
    <status>WAITING_ARRIVAL</status>
</order>
```
* Sample call:
[<address>/showroom/ws/resources/orders/51](<address>/showroom/ws/resources/orders/51)

#### Send mail to customer ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/send
* Method: POST
* Description: Sends a mail to the customer
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/total](<address>/showroom/ws/resources/orders/send)

#### Cancel order ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/cancel
* Method: POST
* Description: Cancel order
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/cancel](<address>/showroom/ws/resources/orders/cancel)

#### Set status to ready status for order ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/ready
* Method: POST
* Description: Set status to ready for order
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/ready](<address>/showroom/ws/resources/orders/ready)

#### Set status to delivered  for order ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/finish
* Method: POST
* Description: Set status to delivered for order
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/finish](<address>/showroom/ws/resources/orders/finish)

#### Retrieves delivery stock ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders/delivery
* Method: POST
* Description: Retrieves delivery stock 
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```

* Response example: 
* * Content:

```
<list>
  <deliveryStatus>
    <id>10701</id>
    <product>
      <id>8655</id>
      <name>Laptop Dell</name>
      <price>2550.0</price>
      <timeStamp>
        <nanos>888000000</nanos>
      </timeStamp>
    </product>
    <serial>1a234b-cxcv-998mljfuwh</serial>
    <stock>1</stock>
    <order>
      <customer>
        <email>user@yahoo.com</email>
        <id>1</id>
        <name>User Name</name>
      </customer>
      <id>51</id>
      <products>
        <id>1</id>
        <name>Baterii Toshiba</name>
        <price>2.5</price>
      </products>
      <products>
        <id>2</id>
        <name>Laptop Dell</name>
        <price>2400.0</price>
      </products>
      <quantum>2402.0</quantum>
      <oDate>2012-12-21T00:00:00+02:00</oDate>
      <status>WAITING_ARRIVAL</status>
    </order>
  </deliveryStatus>  
  ...
</list>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders/delivery](<address>/showroom/ws/resources/orders/delivery)

#### Register order ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/orders
* Method: PUT 
* Description: Create an order and save its content in the data base. This operation updates the delivery stock and availability stock as well.
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<order>
  <customer>
  	<id>2</id>
  </customer>
  <products>
  	<id>8651</id>
  </products>
  <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```

* Response example: 
* * Content:
```
<order>
    <customer>
        <email>user@yahoo.com</email>
        <id>2</id>
        <name>User Name</name>
    </customer>
    <id>8654</id>
    <notifyClient>NO</notifyClient>
    <products>
        <id>8651</id>
        <name>Laptop Dell</name>
        <price>2550.0</price>
        <timeStamp>
            <nanos>332000000</nanos>
        </timeStamp>
    </products>
    <quantum>2550.0</quantum>
    <status>WAITING_ARRIVAL</status>
    <oDate>2014-11-05T00:00:00+02:00</oDate>
</order>
```
* Sample Postman call: 
[<address>/showroom/ws/resources/orders](<address>/showroom/ws/resources/orders)

### Features###
#### Get features by product id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/features/{id} 
* Method: GET 
* Description: Get all features of a product with the given id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1651 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<list>
    <feature>
        <id>2151</id>
        <name>Touchscreen</name>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <value>Da</value>
    </feature>
    ....
     <feature>
        <id>2161</id>
        <name>Slot memorie (tip)</name>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <value>MicroSD (pana la 32 GB)</value>
    </feature>
</list>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/features/1651](<address>/showroom/ws/resources/features/1651)

#### Create new feature for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/features
* Method: PUT 
* Description: Create a feature for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<feature>
	<name>Touchscreen</name>
	<product>
		<id>1651</id>
	</product>
	<value>Da</value>
</feature> 
```

* Response example: 
* * Content:

```
<feature>
	<id>2151</id>
	<name>Touchscreen</name>
	<product>
		<id>1651</id>
		<name>Telefon Huawei G6 Ascend</name>
		<price>770.0</price>
		<timeStamp>
			<nanos>703000000</nanos>
		</timeStamp>
	</product>
	<value>Da</value>
</feature>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/features](<address>/showroom/ws/resources/features)

#### Modify a feature for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/features
* Method: POST 
* Description:Modify a feature for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<feature>
    <id> 2151</id>
    <name>Touchscreen</name>
    <product>
        <id>1651</id>
    </product>
    <value>Nu</value>
</feature> 
```

* Response example: 
* * Content:

```
<feature>
    <id> 2151 </id>
    <name>Touchscreen</name>
    <product>
         <id>1651</id>
    </product>
    <value>Nu</value>
</feature> 
```

* Sample Postman call: 
[<address>/showroom/ws/resources/features](<address>/showroom/ws/resources/features)

### Description###
#### Get product description by product id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/description/{id} 
* Method: GET 
* Description: Get overall description of a product with the given id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 2201
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<productDescription>
    <description>	Huawei este cel mai mare producător de sisteme de telecomunicaţii la nivel mondial, însă în ultimii ani şi-a îndreptat tehnologia şi către zona de consum, lansând telefoane cu Android îndreptate iniţial către cei cu bugete reduse.&#xD;
	De curând însă, producătorul chinez a început să lanseze modele din ce în ce mai competitive pe toate segmentele de piaţă. Totuşi, grosul business-ului de dispozitive mobile al companiei se află la categoria mid-range, unde Huawei continuă să lanseze produse de calitate la preţuri decente, un astfel de dispozitiv fiind şi noul Ascend G6.</description>
    <id>2201</id>
    <product>
        <id>1651</id>
        <name>Telefon Huawei G6 Ascend</name>
        <price>770.0</price>
        <timeStamp>
            <nanos>703000000</nanos>
        </timeStamp>
    </product>
</productDescription>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/description/2201](<address>/showroom/ws/resources/description/2201)

#### Create description for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/description
* Method: PUT
* Description: Create a description for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<productDescription>
    <description>	Huawei este cel mai mare producător de sisteme de telecomunicaţii la nivel mondial, însă în ultimii ani şi-a îndreptat tehnologia şi către zona de consum, lansând telefoane cu Android îndreptate iniţial către cei cu bugete reduse.
	De curând însă, producătorul chinez a început să lanseze modele din ce în ce mai competitive pe toate segmentele de piaţă. Totuşi, grosul business-ului de dispozitive mobile al companiei se află la categoria mid-range, unde Huawei continuă să lanseze produse de calitate la preţuri decente, un astfel de dispozitiv fiind şi noul Ascend G6.</description>
    <product>
        <id>1651</id>
    </product>
</productDescription> 
```

* Response example: 
* * Content:

```
<productDescription>
    <description>	Huawei este cel mai mare producător de sisteme de telecomunicaţii la nivel mondial, însă în ultimii ani şi-a îndreptat tehnologia şi către zona de consum, lansând telefoane cu Android îndreptate iniţial către cei cu bugete reduse.
	De curând însă, producătorul chinez a început să lanseze modele din ce în ce mai competitive pe toate segmentele de piaţă. Totuşi, grosul business-ului de dispozitive mobile al companiei se află la categoria mid-range, unde Huawei continuă să lanseze produse de calitate la preţuri decente, un astfel de dispozitiv fiind şi noul Ascend G6.</description>
    <id>2201</id>
    <product>
        <id>1651</id>
        <name>Telefon Huawei G6 Ascend</name>
        <price>770.0</price>
        <timeStamp>
            <nanos>703000000</nanos>
        </timeStamp>
    </product>
</productDescription> 
```

* Sample Postman call: 
[<address>/showroom/ws/resources/description](<address>/showroom/ws/resources/description)

#### Modify a description for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/description
* Method: POST 
* Description:Modify the overall description for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:
```
<productDescription>
    <description>new content here</description>
    <id>2201</id>
    <product>
        <id>1651</id>
    </product>
</productDescription>
```

* Response example: 
* * Content:

```
<productDescription>
    <description>new content here</description>
    <id>2201</id>
    <product>
        <id>1651</id>
        <name>Telefon Huawei G6 Ascend</name>
        <price>770.0</price>
        <timeStamp>
            <nanos>703000000</nanos>
        </timeStamp>
    </product>
</productDescription> 
```

* Sample Postman call: 
[<address>/showroom/ws/resources/description](<address>/showroom/ws/resources/description)

### Feature description###
#### Get feature descriptions by product id ####
* Access: admin, operator
* URL: <host.port>/appContext/ws/resources/products/featureDescription/{id} 
* Method: GET 
* Description: Get all feature descriptions of a product with the given id. 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1651
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
<list>
    <featureDescription>
    <description>Priveste Ascend G6 4G si vei observa imediat ceea ce il diferentiaza de restul. Incredibil de subtire, 7.7 mm, impecabil, cu margini curbate elegant, trimite design-ul smartphone-ului la un nou nivel de perfectiune.</description>
    <id>2251</id>
    <imageURL>6.jpg</imageURL>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <sectionNumber>1</sectionNumber>
        <title>Slim design</title>
</featureDescription>
....
<featureDescription>
        <description>Phone Manager - scaneaza, verifica setarile si optimizeaza instant telefonul, folosind doar o atingere.</description>
        <id>2306</id>
        <imageURL>12.jpg</imageURL>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <sectionNumber>7</sectionNumber>
        <title>Phone Manager</title>
    </featureDescription>
</list>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/featureDescription/1651](<address>/showroom/ws/resources/featureDescription/1651)

#### Create new feature description for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/featureDescription
* Method: PUT
* Description: Create a feature description section for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<featureDescription>
        <description>Phone Manager - scaneaza, verifica setarile si optimizeaza instant telefonul, folosind doar o atingere.</description>
        <imageURL>12.jpg</imageURL>
        <product>
            <id>1651</id>
        </product>
        <sectionNumber>7</sectionNumber>
        <title>Phone Manager</title>
</featureDescription>
```

* Response example: 
* * Content:

```
<featureDescription>
        <description>Phone Manager - scaneaza, verifica setarile si optimizeaza instant telefonul, folosind doar o atingere.</description>
        <imageURL>12.jpg</imageURL>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <sectionNumber>7</sectionNumber>
        <title>Phone Manager</title>
</featureDescription>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/featureDescription](<address>/showroom/ws/resources/featureDescription)

#### Modify a feature description for a product ####
* Access: admin
* URL: <host.port>/appContext/ws/resources/products/featureDescription
* Method: POST 
* Description:Modify a feature description for an existing product
* Header params:
* * Authorization = token
* Request example: 
* * Content:

```
<featureDescription>
        <description>Phone Manager - scaneaza, verifica setarile si optimizeaza instant telefonul, folosind doar o atingere.</description>
        <imageURL>12.jpg</imageURL>
        <product>
            <id>1651</id>
        </product>
        <sectionNumber>7</sectionNumber>
        <title>New Title</title>
</featureDescription>
```

* Response example: 
* * Content:

```
<featureDescription>
        <description>Phone Manager - scaneaza, verifica setarile si optimizeaza instant telefonul, folosind doar o atingere.</description>
        <imageURL>12.jpg</imageURL>
        <product>
            <id>1651</id>
            <name>Telefon Huawei G6 Ascend</name>
            <price>770.0</price>
            <timeStamp>
                <nanos>703000000</nanos>
            </timeStamp>
        </product>
        <sectionNumber>7</sectionNumber>
        <title>New Title</title>
</featureDescription>
```

* Sample Postman call: 
[<address>/showroom/ws/resources/featureDescription](<address>/showroom/ws/resources/featureDescription)

## Users ##
### Register user  ###
* Access: admin
* URL: <host.port>/appContext/ws/users
* Method: PUT 
* Description: Create a new user and store credentials in the database.
* Request example: 
* * Content:

```
<list>
    <users>
        <username>username</username>
        <password>password</password>
        <enabled>1</enabled>
    </users>
    <authorities>
        <authority>OPERATOR</authority>
        <username>username</username>
    </authorities>
</list>
```

* Response example: 
* * Content:

```
<users>
    <enabled>1</enabled>
    <id>2904</id>
    <password>2fa7bba4b7e199ac951dfcbed602fb61d291a47b02293266b2114c76242fe714da3847ab2117c682</password>
    <username>username</username>
</users>
```

* Sample Postman call: 
[<address>/showroom/ws/users](<address>/showroom/ws/users)

### Register user for web service ###
* Access: admin
* URL: <host.port>/appContext/ws/users/singup
* Method: PUT 
* Description: Create a new user that can consume web services and store credentials in the database.
* Request example: 
* * Content:

```
<users>
  <username>username</username>
  <password>password</password>
</users>
```

* Response example: 
* * Content:

```
<users>
    <enabled>1</enabled>
    <id>2904</id>
    <password>2fa7bba4b7e199ac951dfcbed602fb61d291a47b02293266b2114c76242fe714da3847ab2117c682</password>
    <username>username</username>
</users>
```

* Sample Postman call: 
[<address>/showroom/ws/users/singup](<address>/showroom/ws/users/singup)

### Authenticate user for web service ###
* Access: any
* URL: <host.port>/appContext/ws/users/authentication
* Method: PUT 
* Description: Authenticate user with credentials stored in the database and return a token that the user can use to acces web services
* Request example: 
* * Content:

```
<users>
  <username>username</username>
  <password>password</password>
</users>
```

* Response example: username:1424871084775:b468fadf3d78fdd0ddcdd4223a0ff0b5d43e9ab157b96b932609d4d589d32b0465bf849947c986deec24c76da5b0ba3c47c4e50c652738a415726987435d2417

* Sample Postman call: 
[<address>/showroom/ws/users/authentication](<address>/showroom/ws/users/authentication)

##Internationalization##
 ### Get json###

* Access: admin, operator, user
* URL: <host.port>/appContext/ws/bundle/{langKey}
* Method: GET 
* Description: Get information from the bundle file for a specified language and convert it into a json format string
* URL params: 
* * Required: langKey= [string]
* * Example: langKey = en 
* Header params:
* * Authorization = token
* Response example: 
* * Content:

```
#!json

{
    "product-stock": "Product Stock",
    "product-name": "Product Name",
    "searchWord": "Search",
    "cancel": "Cancel",
    "customer": "Customer",
    "WAITING_ARRIVAL": "Waiting arrival",
    "PLACED": "Placed",
    "show-status": "Show status",
    "newTry": "Try Again",
    "description": "Description",
    "value": "Value",
    "login": "Log in",
    "feature": "Feature",
    "quantity": "Quantity",
    "incorrect": "Incorrect credentials",
    "product-id": "Product Code",
    "sign-up": "Sign Up",
    "supplies": "Supplies",
    "index": "Index",
    "cancelOrderButton": "Cancel order",
    "status": "Order Status",
    "productDetailButton": "Product details",
    "order-id": "Order id",
    "CANCELED": "Canceled",
    "READY_FOR_PICKUP": "Ready for pickup",
    "filter": "Filter",
    "update": "Update",
    "home": "Home",
    "addDialogHeader": "Add",
    "link": "Visit us on our web page",
    "DELIVERED": "Delivered",
    "date": "Date",
    "customer-name": "Customer Name",
    "id": "Id",
    "customerId": "Customer Id",
    "order": "Orders",
    "quantum": "Quantum",
    "ARRIVED": "Arrived",
    "deliverOrderButton": "Set order to delivered",
    "sendDocumentButton": "Send document to customer",
    "changeStatusButton": "Change current status of this order",
    "product": "Products",
    "hello": "Hello",
    "product-price": "Product Price",
    "addQuantityButton": "Add quantity",
    "logout": "Log out",
    "addProductSeries": "Add product series",
    "chooseStatus": "Choose Status",
    "actions": "Actions"
}
```
* Sample Postman call: 
[<address>/showroom/ws/resources/bundle/en](<address>/showroom/ws/resources/bundle/en)