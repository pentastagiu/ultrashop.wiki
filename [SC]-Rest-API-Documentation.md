- [Overview](#overview)
- [Resources](#resources)
  - [Authorities](#authorities)
    - [Get authorities by username](#get-authorities-by-username)
    - [Get authorities](#get-authorities)
    - [Post authorities](#post-authorities)
    - [Put authorities](#put-authorities)
    - [Get authorities by user token](#get-authorities-by-user-token)
  - [Product](#product)
    - [Get products](#get-products)
    - [Get products by supplier id](#get-products-by-supplier-id)
    - [Get product by id](#get-product-by-id)
    - [Put product](#put-product)
    - [Post product](#post-product)
    - [Delete product](#delete-product)
    - [Count products](#count-products)
    - [Get products per page](#get-products-per-page)
  - [Supplier](#supplier)
    - [Get suppliers](#get-suppliers)
    - [Get supplier by id](#get-supplier-by-id)
    - [Post supplier](#post-supplier)
    - [Put supplier](#put-supplier)
    - [Delete supplier](#delete-supplier)
    - [Count active suppliers](#count-active-suppliers)
    - [Count inactive suppliers](#count-inactive-suppliers)
    - [Get suppliers per page](#get-suppliers-per-page)
  - [Stock](#stock)
    - [Get stocks](#get-stocks)
    - [Get stock by id](#get-stock-by-id)
    - [Put stock](#put-stock)
    - [Post stock](#post-stock)
    - [Delete stock](#delete-stock)
    - [Get stocks by supplier id](#get-stocks-by-supplier-id)
    - [Count stocks](#count-stocks)
    - [Get stocks per page](#get-stocks-per-page)
  - [Order](#order)
    - [Get orders](#get-orders)
    - [Get order by id](#get-order-by-id)
    - [Put order](#put-order)
    - [Post order](#post-order)
    - [Delete order](#delete-order)
    - [Count orders](#count-orders)
    - [Get orders per page](#get-orders-per-page)
  - [User](#user)
    - [Get user by username](#get-user-by-username)
    - [Get operators](#get-operators)
    - [Delete operator](#delete-operator)
    - [Change password](#change-password)

# Overview #
This document describes the REST services and resources provided by the application SupplierCenter.

# Resources #

## Authorities ##
### Get authorities by username ###
* URL: <host port>/appContext/resources/authorities/{username}
* Method: GET
* Description: Get authorities for an username
* URL params:
   * Required: username = [String]
   * Example: username = admin
* Response example:
   * Content:
```
<authorities>
	<id>1</id>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)

### Get authorities ###
* URL: <host port>/appContext/resources/authorities
* Method: GET
* Description: Get all authorities
* Response example:
   * Content:
```
<authorities>
	<id>1</id>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)


### Get authorities ###
* URL: <host port>/appContext/resources/authorities
* Method: GET
* Description: Get all authorities
* Response example:
   * Content:
```
<authorities>
	<id>1</id>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)

### Post authorities ###
* URL:  <host port>/appContext/resources/authorities
* Method: POST
* Descriprion: Post authorities
* Request example:
     * Content
```
<authorities>
	<id>1</id>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)

### Put authorities ###
* URL:  <host port>/appContext/resources/authorities
* Method: PUT
* Descriprion: Put authorities
* Request example:
     * Content
```
<authorities>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)

### Get authorities by user token ###
* URL: <host port>/appContext/resources/authorities
* Method: GET
* Description: Get authorities for an user
* Response example:
   * Content:
```
<authorities>
	<id>1</id>
	<username>admin</username>
	<authority>ADMIN</authority>
</authorities>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities/isAdmin](<address>suppliercenter/ws/resources/authorities/isAdmin)

## Product ##
### Get products ###
* URL: <host port>/appContext/resources/products
* Method: GET
* Description: Get all products
* Response example:
     * Content: 
```
<products>
     <product>
	   <id>101</id>
	   <name>TV Smart LED</name>
	   <price>328</price>
	   <supplier>
		   <id>51</id>
		   <name>Samsung</name>
		   <email>sam@samsung.com</email>
		   <contactDetails>Bucharest, Romania</contactDetails>
		   <active>true</active>
	   </supplier>
     </product>
.......
<products>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products](<address>suppliercenter/ws/resources/products)

### Get products by supplier id ###
* URL: <host port>/appContext/resources/products/supplierId={id}
* Method: GET
* Description: Find all products from a supplier
* URL params:
     * Required: supplierId: [Integer]
     * Example: supplierId = 51
* Response example:
     * Content:
```
<products>
     <product>
	   <id>101</id>
	   <name>TV Smart LED</name>
	   <price>328</price>
	   <supplier>
		   <id>51</id>
		   <name>Samsung</name>
		   <email>sam@samsung.com</email>
		   <contactDetails>Bucharest, Romania</contactDetails>
		   <active>true</active>
	   </supplier>
     </product>
.......
<products>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products/supplierId=51](<address>suppliercenter/ws/resources/products/supplierId=51)

### Get product by id ###
* URL: <host port>/appContext/resources/products/{id}
* Method: GET
* Description: Find a product by id
* URL params:
     * Required: id: [Integer]
     * Example: id = 101
* Response example:
     * Content:
```
<product> 
     <id>101</id>
     <name>TV Smart LED</name>
     <price>328</price>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
</product>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products/101](<address>suppliercenter/ws/resources/products/101)

### Put product ###
* URL: <host port>/appContext/resources/products
* Method: PUT
* Description: Create a product
* Request example:
     * Content: 
```
<product>
     <name>Telephone S6</name>
     <price>523</price>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
</product>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products](<address>suppliercenter/ws/resources/products)

### Post product ###
* URL: <host port>/appContext/resources/products
* Method: POST
* Description: Update a product
* Request example:
     * Content: 
```
<product>
     <name>Telephone S6</name>
     <price>523</price>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
</product>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products](<address>suppliercenter/ws/resources/products)

### Delete product ###
* URL: <host port>/appContext/resources/products
* Method: DELETE
* Description: Delete a product
* Request example:
     * Content: 
```
<product>
     <name>Telephone S6</name>
     <price>523</price>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
</product>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products](<address>suppliercenter/ws/resources/products)

### Count products ###
* URL: <host port>/appContext/resources/products/count
* Method: GET
* Description: Count the products from database
* Response example:
     * Content:
```
482
```

   * Sample call:
  [<address>suppliercenter/ws/resources/products/count](<address>suppliercenter/ws/resources/products/count)

### Get products per page ###
* URL: URL: <host port>/appContext/resources/products/pageIndex={pageIndex}/offset={offset}
* Method: GET
* Descriprion: Get products per page by offset
* URL params:
     * Required:
          * pageIndex: [Integer] 
          * offset: [Integer] 
     * Example:
          * pageIndex = 1
          * offset = 10
* Response example:
     * Content:
```
<products>
     <product>
	   <id>101</id>
	   <name>TV Smart LED</name>
	   <price>328</price>
	   <supplier>
		   <id>51</id>
		   <name>Samsung</name>
		   <email>sam@samsung.com</email>
		   <contactDetails>Bucharest, Romania</contactDetails>
		   <active>true</active>
	   </supplier>
     </product>
.......
<products>
``` 

   * Sample call:
  [<address>suppliercenter/ws/resources/products/pageIndex=1/offset=10](<address>suppliercenter/ws/resources/products/pageIndex=1/offset=10)

## Supplier ##
### Get suppliers ###
* URL: <host port>/appContext/resources/suppliers
* Method: GET
* Description: Get all suppliers
* Response example: 
     * Content: 
```
<suppliers>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
.......
</suppliers>
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers](<address>suppliercenter/ws/resources/suppliers)

### Get supplier by id ###
* URL: <host port>/appContext/resources/suppliers/{id}
* Method: GET
* Description: Get supplier by id
* URL params: 
     * Required: id [Integer]
     * Example: id = 51
* Response example: 
     * Content: 
```
<supplier>
     <id>51</id>
     <name>Samsung</name>
     <email>sam@samsung.com</email>
     <contactDetails>Bucharest, Romania</contactDetails>
     <active>true</active>
</supplier>
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers/51](<address>suppliercenter/ws/resources/suppliers/51)

### Post supplier ###
* URL: <host port>/appContext/resources/suppliers
* Method: POST
* Description: Post supplier
* Request example: 
     * Content: 
```
<supplier>
     <id>51</id>
     <name>Samsung</name>
     <email>sam@samsung.com</email>
     <contactDetails>Bucharest, Romania</contactDetails>
     <active>true</active>
</supplier>
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers](<address>suppliercenter/ws/resources/suppliers)

### Put supplier ###
* URL: <host port>/appContext/resources/suppliers
* Method: PUT
* Description: Put supplier
* Request example: 
     * Content: 
```
<supplier>
     <name>Microsoft</name>
     <email>m.mic@microsoft.com</email>
     <contactDetails>Bucharest, Romania</contactDetails>
     <active>true</active>
</supplier>
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers](<address>suppliercenter/ws/resources/suppliers)

### Delete supplier ###
* URL: <host port>/appContext/resources/suppliers
* Method: DELETE
* Description: Delete supplier
* Request example: 
     * Content: 
```
<supplier>
     <id></id>
     <name>Microsoft</name>
     <email>m.mic@microsoft.com</email>
     <contactDetails>Bucharest, Romania</contactDetails>
     <active>true</active>
</supplier>
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers](<address>suppliercenter/ws/resources/suppliers)

### Count active suppliers ###
* URL: <host port>/appContext/resources/suppliers/count-active
* Method: GET
* Description: Count active suppliers
* Response example: 
     * Content: 
```
231
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers/count-active](<address>suppliercenter/ws/resources/suppliers/count-active)

### Count inactive suppliers ###
* URL: <host port>/appContext/resources/suppliers/count-inactive
* Method: GET
* Description: Count inactive suppliers
* Response example: 
     * Content: 
```
183
```
   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers/count-inactive](<address>suppliercenter/ws/resources/suppliers/count-inactive)

### Get suppliers per page ###
* URL: <host port>/appContext/resources/suppliers/pageIndex={pageIndex}/offset={offset}
* Method: GET
* Description: Get suppliers per page by offset
* URL params:
     * Required:
          * pageIndex: [Integer] 
          * offset: [Integer] 
     * Example:
          * pageIndex = 1
          * offset = 10
* Response example:
     * Content:

```
<suppliers>
     <supplier>
          <id>51</id>
          <name>Samsung</name>
          <email>sam@samsung.com</email>
          <contactDetails>Bucharest, Romania</contactDetails>
          <active>true</active>
     </supplier>
.......
</suppliers>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/suppliers/pageIndex=1/offset=10](<address>suppliercenter/ws/resources/suppliers/pageIndex=1/offset=10)

## Stock ##
### Get stocks ###
* URL: <host port>/appContext/resources/stocks
* Method = GET
* Description: Get all stocks
* Response example:
     * Content: 
```
<stocks>
	<stock>
		<id>107</id>
		<product>
			<id>105</id>
			<name>Mouse</name>
			<price>29</price>
			<supplier>
				<id>104</id>
				<name>Microsoft</name>
				<email>m.mic@microsoft.com</email>
				<contactDetails>Bucharest, Romania</contactDetails>
				<active>true</active>
			</supplier>
		</product>
		<amount>64</amount>
		<supplier>
			<id>104</id>
			<name>Microsoft</name>
			<email>m.mic@microsoft.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</stock>
...........
</stocks>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks](<address>suppliercenter/ws/resources/stocks)

### Get stock by id ###
* URL: <host port>/appContext/resources/stocks/{id}
* Method = GET
* Description: Get a stock by id
* URL params:
     * Required: id [Integer]
     * Example: id=107
* Response example:
     * Content: 
```
<stock>
	<id>107</id>
	<product>
		<id>105</id>
		<name>Mouse</name>
		<price>29</price>
		<supplier>
			<id>104</id>
			<name>Microsoft</name>
			<email>m.mic@microsoft.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<amount>64</amount>
	<supplier>
		<id>104</id>
		<name>Microsoft</name>
		<email>m.mic@microsoft.com</email>
		<contactDetails>Bucharest, Romania</contactDetails>
		<active>true</active>
	</supplier>
</stock>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks/107](<address>suppliercenter/ws/resources/stocks/107)

### Put stock ###
* URL: <host port>/appContext/resources/stocks
* Method = PUT
* Description: Put a stock
* Request example:
     * Content: 
```
<stock>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<amount>54</amount>
	<supplier>
		<id>51</id>
		<name>Samsung</name>
		<email>sam@samsung.com</email>
		<contactDetails>Bucharest, Romania</contactDetails>
		<active>true</active>
	</supplier>
</stock>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks](<address>suppliercenter/ws/resources/stocks)

### Post stock ###
* URL: <host port>/appContext/resources/stocks
* Method = POST
* Description: Post a stock
* Request example:
     * Content: 
```
<stock>
	<id>106</id>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<amount>54</amount>
	<supplier>
		<id>51</id>
		<name>Samsung</name>
		<email>sam@samsung.com</email>
		<contactDetails>Bucharest, Romania</contactDetails>
		<active>true</active>
	</supplier>
</stock>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks](<address>suppliercenter/ws/resources/stocks)

### Delete stock ###
* URL: <host port>/appContext/resources/stocks
* Method = DELETE
* Description: Delete a stock
* Request example:
     * Content: 
```
<stock>
	<id>106</id>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<amount>54</amount>
	<supplier>
		<id>51</id>
		<name>Samsung</name>
		<email>sam@samsung.com</email>
		<contactDetails>Bucharest, Romania</contactDetails>
		<active>true</active>
	</supplier>
</stock>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks](<address>suppliercenter/ws/resources/stocks)

### Get stocks by supplier id ###
* URL: <host port>/appContext/resources/stocks/supplier/{id}
* Method = GET
* Description: Get all stocks from a particular supplier
* URL params: 
     * Required: supplier id [Integer]
     * Example: id = 104
* Response example:
     * Content: 
```
<stocks>
	<stock>
		<id>107</id>
		<product>
			<id>105</id>
			<name>Mouse</name>
			<price>29</price>
			<supplier>
				<id>104</id>
				<name>Microsoft</name>
				<email>m.mic@microsoft.com</email>
				<contactDetails>Bucharest, Romania</contactDetails>
				<active>true</active>
			</supplier>
		</product>
		<amount>64</amount>
		<supplier>
			<id>104</id>
			<name>Microsoft</name>
			<email>m.mic@microsoft.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</stock>
...........
</stocks>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks/supplier/106](<address>suppliercenter/ws/resources/stocks/supplier/106)

### Count stocks ###
* URL: <host port>/appContext/resources/stocks/count
* Method = GET
* Description:Count all stocks
* Response example:
     * Content: 
```
145
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks/count](<address>suppliercenter/ws/resources/stocks/count)

### Get stocks per page ###
* URL: <host port>/appContext/resources/stocks//pageIndex={pageIndex}/offset={offset}
* Method = GET
* Description: Get stocks per page by offset
* URL params:
     * Required:
          * pageIndex: [Integer] 
          * offset: [Integer] 
     * Example:
          * pageIndex = 1
          * offset = 10
* Response example:
     * Content: 
```
<stocks>
	<stock>
		<id>107</id>
		<product>
			<id>105</id>
			<name>Mouse</name>
			<price>29</price>
			<supplier>
				<id>104</id>
				<name>Microsoft</name>
				<email>m.mic@microsoft.com</email>
				<contactDetails>Bucharest, Romania</contactDetails>
				<active>true</active>
			</supplier>
		</product>
		<amount>64</amount>
		<supplier>
			<id>104</id>
			<name>Microsoft</name>
			<email>m.mic@microsoft.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</stock>
...........
</stocks>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/stocks/pageIndex=1/offset=10](<address>suppliercenter/ws/resources/stocks/pageIndex=1/offset=10)

## Order ##
### Get orders ###
* URL: <host port>/appContext/resources/orders
* Method: GET
* Description: Get all orders
* Response example:
     * Content:

```
<orders>
	<order>
		<id>109</id>
		<product>
			<id>105</id>
			<name>Mouse</name>
			<price>29</price>
			<supplier>
				<id>104</id>
				<name>Microsoft</name>
				<email>m.mic@microsoft.com</email>
				<contactDetails>Bucharest, Romania</contactDetails>
				<active>true</active>
			</supplier>
		</product>
		<quantity>3</quantity>
		<expectedDate>2015-07-31</expectedDate>
		<deliveredDate />
		<status>PLACED</status>
	</order>
.........
</orders>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders](<address>suppliercenter/ws/resources/orders)
 
### Get order by id ###
* URL: <host port>/appContext/resources/orders/{id}
* Method: GET
* Description: Get order by id
* URL params: 
     * Required: id [Integer]
     * Example: id = 109
* Response example:
     * Content:

```
<order>
	<id>109</id>
	<product>
		<id>105</id>
		<name>Mouse</name>
		<price>29</price>
		<supplier>
			<id>104</id>
			<name>Microsoft</name>
			<email>m.mic@microsoft.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<quantity>3</quantity>
	<expectedDate>2015-07-31</expectedDate>
	<deliveredDate />
	<status>PLACED</status>
</order>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders/109](<address>suppliercenter/ws/resources/orders/109)
 
### Put order ###
* URL: <host port>/appContext/resources/orders
* Method: PUT
* Description: Put order 
* Request example:
     * Content:

```
<order>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<quantity>4</quantity>
	<expectedDate>2015-07-30</expectedDate>
	<deliveredDate />
	<status>PLACED</status>
</order>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders](<address>suppliercenter/ws/resources/orders)
 
### Post order ###
* URL: <host port>/appContext/resources/orders
* Method: POST
* Description: Post order 
* Request example:
     * Content:

```
<order>
	<id>11</id>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<quantity>14</quantity>
	<expectedDate>2015-07-30</expectedDate>
	<deliveredDate />
	<status>PLACED</status>
</order>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders](<address>suppliercenter/ws/resources/orders)
 
### Delete order ###
* URL: <host port>/appContext/resources/orders
* Method: DELETE
* Description: Delete order 
* Request example:
     * Content:

```
<order>
	<id>11</id>
	<product>
		<id>11</id>
		<name>Telephone S6</name>
		<price>532</price>
		<supplier>
			<id>51</id>
			<name>Samsung</name>
			<email>sam@samsung.com</email>
			<contactDetails>Bucharest, Romania</contactDetails>
			<active>true</active>
		</supplier>
	</product>
	<quantity>14</quantity>
	<expectedDate>2015-07-30</expectedDate>
	<deliveredDate />
	<status>PLACED</status>
</order>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders](<address>suppliercenter/ws/resources/orders)
 

### Count orders ###
* URL: <host port>/appContext/resources/orders/count
* Method: GET
* Description: Count all orders
* Response example:
     * Content:

```
183
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders/count](<address>suppliercenter/ws/resources/orders/count)
 
### Get orders per page ###
* URL: <host port>/appContext/resources/orders/pageIndex={pageIndex}/offset={offset}
* Method = GET
* Description: Get orders per page by offset
* URL params:
     * Required:
          * pageIndex: [Integer] 
          * offset: [Integer] 
     * Example:
          * pageIndex = 1
          * offset = 10
* Response example:
     * Content: 
```
<orders>
	<order>
		<id>109</id>
		<product>
			<id>105</id>
			<name>Mouse</name>
			<price>29</price>
			<supplier>
				<id>104</id>
				<name>Microsoft</name>
				<email>m.mic@microsoft.com</email>
				<contactDetails>Bucharest, Romania</contactDetails>
				<active>true</active>
			</supplier>
		</product>
		<quantity>3</quantity>
		<expectedDate>2015-07-31</expectedDate>
		<deliveredDate />
		<status>PLACED</status>
	</order>
.........
</orders>
```
 
   * Sample call:
  [<address>suppliercenter/ws/resources/orders/pageIndex=1/offset=10](<address>suppliercenter/ws/resources/orders/pageIndex=1/offset=10)

## User ##
### Get user by username ###
* URL: <host port>/appContext/resources/users/{username}
* Method: GET
* Description: Get an user by username
* URL params: 
     * Required: username [String]
     * Example: admin
* Response example:
     * Content:
```
<user>
	<id>1</id>
	<username>admin</username>
	<token>172eee54aa664e9dd0536b063796e54e</token>
	<usersalt>123</usersalt>
</user>

```

   * Sample call:
  [<address>suppliercenter/ws/resources/users/admin](<address>suppliercenter/ws/resources/users/admin)

### Get operators ###
* URL: <host port>/appContext/resources/users/operators
* Method: GET
* Description: Get all operators
* Response example:
     * Content:
```
<users>
     <user>
          <id>52</id>
          <username>nicu</username>
          <token>4bf4dc9661c9d4e6ea40f84a15af43a8</token>
          <usersalt>7455200306</usersalt>
     </user>
...........
</users>

```

   * Sample call:
  [<address>suppliercenter/ws/resources/users/operators](<address>suppliercenter/ws/resources/users/operators)

### Delete operator ###
* URL: <host port>/appContext/resources/users/operators
* Method: DELETE
* Description: Delete a particular operator
* Request example: 
     * Content: 
```
<user>
     <id>52</id>
     <username>nicu</username>
     <token>4bf4dc9661c9d4e6ea40f84a15af43a8</token>
     <usersalt>7455200306</usersalt>
</user>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/users/operators](<address>suppliercenter/ws/resources/users/operators)

### Change password ###
* URL: host port>/appContext/resources/users/changePassword
* Method: POST
* Description: Change password for an operator
* Request example:
     * Content:
```
<wrapperUser>
     <username>admin</username>
     <password>changedpassword</password>
</wrapperUser>
```

   * Sample call:
  [<address>suppliercenter/ws/resources/users/changePassword](<address>suppliercenter/ws/resources/users/changePassword)