- [Overview](#overview)
- [Resources](#resources)
  - [Product](#product)
    - [Get products](#get-products)
    - [Get product by id](#get-product-by-id)
    - [Put product](#put-product)
    - [Post product](#post-product)
    - [Delete product](#delete-product)
  - [Product stock](#product-stock)
    - [Get products stocks](#get-products-stocks)
    - [Get product stock by id](#get-product-stock-by-id)
    - [Put product stock](#put-product-stock)
    - [Post product stock](#post-product-stock)
    - [Delete product stock](#delete-product-stock)
  - [Product category](#product-category)
    - [Get products categories](#get-products-categories)
    - [Get product category by id](#get-product-category-by-id)
    - [Put product category](#put-product-category)
    - [Post product category](#post-product-category)
    - [Delete product category](#delete-product-category)
  - [Product description](#product-description)
    - [Get products descriptions](#get-products-descriptions)
    - [Get product description by id](#get-product-description-by-id)
    - [Put product description](#put-product-description)
    - [Post product description](#post-product-description)
    - [Delete product description](#delete-product-description)
  - [Product feature](#product-feature)
    - [Get products features](#get-products-features)
    - [Get product feature by id](#get-product-feature-by-id)
    - [Put product feature](#put-product-feature)
    - [Post product feature](#post-product-feature)
    - [Delete product feature](#delete-product-feature)
  - [Product image](#product-image)
    - [Get products images](#get-products-images)
    - [Get product image by id](#get-product-image-by-id)
    - [Put product image](#put-product-image)
    - [Post product image](#post-product-image)
    - [Delete product image](#delete-product-image)
  - [Product presentation](#product-presentation)
    - [Get products presentations](#get-products-presentations)
    - [Get product presentation by id](#get-product-presentation-by-id)
    - [Put product presentation](#put-product-presentation)
    - [Post product presentation](#post-product-presentation)
    - [Delete product presentation](#delete-product-presentation)
  - [Category](#category)
    - [Get categories](#get-categories)
    - [Get category by id](#get-category-by-id)
    - [Put category](#put-category)
    - [Post category](#post-category)
    - [Delete category](#delete-category)
  - [Feature](#feature)
    - [Get features](#get-features)
    - [Get feature by id](#get-feature-by-id)
    - [Put feature](#put-feature)
    - [Post feature](#post-feature)
    - [Delete feature](#delete-feature)
  - [Order](#order)
    - [Get orders](#get-orders)
    - [Get order by id](#get-order-by-id)
    - [Put order](#put-order)
    - [Post order](#post-order)
    - [Delete order](#delete-order)
  - [Order stock](#order-stock)
    - [Get orders stocks](#get-orders-stocks)
    - [Get order stock by id](#get-order-stock-by-id)
    - [Put order stock](#put-order-stock)
    - [Post order stock](#post-order-stock)
    - [Delete order stock](#delete-order-stock)
  - [Order guarantee](#order-guarantee)
    - [Get orders guarantees](#get-orders-guarantees)
    - [Get order guarantee by id](#get-order-guarantee-by-id)
    - [Put order guarantee](#put-order-guarantee)
    - [Post order guarantee](#post-order-guarantee)
    - [Delete order guarantee](#delete-order-guarantee)
  - [User](#user)
    - [Get users](#get-users)
    - [Get user by id](#get-user-by-id)
    - [Put user](#put-user)
    - [Post user](#post-user)
    - [Delete user](#delete-user)
  - [User Authority](#user-authority)
    - [Get users authorities](#get-users-authorities)
    - [Get user authority by id](#get-user-authority-by-id)
    - [Put user authority](#put-user-authority)
    - [Post user authority](#post-user-authority)
    - [Delete user authority](#delete-user-authority)
  - [Customer](#customer)
    - [Get customers](#get-customers)
    - [Get customer by id](#get-customer-by-id)
    - [Put customer](#put-customer)
    - [Post customer](#post-customer)
    - [Delete customer](#delete-customer)
  - [Card](#card)
    - [Get cards](#get-cards)
    - [Get card  by id](#get-card--by-id)
    - [Put card](#put-card)
    - [Post card](#post-card)
    - [Delete card](#delete-card)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Overview #
This document describes the REST services and resources provided by the application ultrashop.

# Resources #
## Product ##

### Get products ###
* URL: <host.port>/appContext/ws/products
* Method: GET 
* Description: Get products
* Response example: 
* * Content:

```
<products>
    <product>
        <id>1</id>
        <name>Mouse Asus</name>
        <price>120.0</price>
    </product>
    <product>
        <id>2</id>
        <name>Mouse Dell</name>
        <price>60.0</price>
    </product>
     ...
</products>
```
* Sample call: [/suppliercenter/ws/products]()
[<address>/ultrashop/ws/products](<address>/ultrashop/ws/products)

### Get product by id ###
* URL: <host.port>/appContext/ws/products/{id} 
* Method: GET 
* Description: Get product by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1 
* Response example: 
* * Content:

```
<product>
    <id>1</id>
    <name>Mouse Asus</name>
    <price>120.0</price>
</product>
```
* Sample call:
[<address>/ultrashop/ws/products/1](<address>/ultrashop/ws/products/1)

### Put product  ###
* URL: <host.port>/appContext/ws/products
* Method: PUT
* Description: Put product
* Request example: 
* * Content:

```
<product>
    <name>Mouse Asus</name>
    <price>120.0</price>
</product>
```
* Sample call: 
[<address>ultrashop/ws/products](<address>ultrashop/ws/products)

### Post product  ###
* URL: <host.port>/appContext/ws/products
* Method: POST
* Description: Post product
* Request example: 
* * Content:

```
<product>
    <id>1</id>
    <name>Mouse Asus</name>
    <price>70.0</price>
</product>
```
* Sample call: 
[<address>ultrashop/ws/products](<address>ultrashop/ws/products)

### Delete product  ###
* URL: <host.port>/appContext/ws/products
* Method: DELETE
* Description: Delete product
* Request example: 
* * Content:

```
<product>
    <id>1</id>
    <name>Mouse Asus</name>
    <price>70.0</price>
</product>
```
* Sample call: 
[<address>ultrashop/ws/products](<address>ultrashop/ws/products)

## Product stock ##

### Get products stocks ###
* URL: <host.port>/appContext/ws/products/stocks
* Method: GET 
* Description: Get products stocks 
* Response example: 
* * Content:

```
<availabilityStocks>
    <availabilityStock>
        <id>1</id>
        <product>
            <id>1</id>
            <name>Mouse Asus</name>
            <price>120.0</price>
        </product>
        <stock>3</stock>
    </availabilityStock>
    <availabilityStock>
        <id>2</id>
        <product>
            <id>2</id>
            <name>Mouse Dell</name>
            <price>60.0</price>
        </product>
        <stock>5</stock>
    </availabilityStock>
    ...
</availabilityStocks>
```
* Sample call: 
[<address>/ultrashop/ws/products/stocks](<address>/ultrashop/ws/products/stocks)

### Get product stock by id ###
* URL: <host.port>/appContext/ws/products/stocks/{id} 
* Method: GET 
* Description: Get product stock by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1 
* Response example: 
* * Content:

```
<availabilityStock>
    <id>1</id>
    <product>
        <id>1</id>
        <name>Mouse Asus</name>
        <price>120.0</price>
    </product>
    <stock>3</stock>
</availabilityStock>
```
* Sample call:
[<address>/ultrashop/ws/products/stocks/1](<address>/ultrashop/ws/products/stocks/1)

### Put product stock  ###
* URL: <host.port>/appContext/ws/products/stocks
* Method: PUT
* Description: Put product stock
* Request example: 
* * Content:

```
<availabilityStock>
    <product>
        <id>1</id>
        <name>Mouse Asus</name>
        <price>120.0</price>
    </product>
    <stock>3</stock>
</availabilityStock>
```
* Sample call: 
[<address>ultrashop/ws/products/stock](<address>ultrashop/ws/products/stock)

### Post product stock ###
* URL: <host.port>/appContext/ws/products/stocks
* Method: POST
* Description: Post product stock
* Request example: 
* * Content:

```
<availabilityStock>
    <id>1</id>
    <product>
        <id>1</id>
        <name>Mouse Asus</name>
        <price>120.0</price>
    </product>
    <stock>16</stock>
</availabilityStock>
```
* Sample call: 
[<address>ultrashop/ws/products/stocks](<address>ultrashop/ws/products/stocks)

### Delete product stock ###
* URL: <host.port>/appContext/ws/products/stocks
* Method: DELETE
* Description: Delete product stock
* Request example: 
* * Content:

```
<availabilityStock>
    <id>1</id>
    <product>
        <id>1</id>
        <name>Mouse Asus</name>
        <price>120.0</price>
    </product>
    <stock>3</stock>
</availabilityStock>
```
* Sample call: 
[<address>ultrashop/ws/products/stock](<address>ultrashop/ws/products/stock)

## Product category ##

### Get products categories ###
* URL: <host.port>/appContext/ws/products/categories
* Method: GET 
* Description: Get products categories
* Response example: 
* * Content:

```
<productCategories>
    <productCategory>
        <category>
            <id>153</id>
            <name>Genti</name>
            <parent>151</parent>
        </category>
        <id>2252</id>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
    </productCategory>
    <productCategory>
        <category>
            <id>154</id>
            <name>Mouse</name>
            <parent>151</parent>
        </category>
        <id>251</id>
        <product>
            <id>1</id>
            <name>Mouse Asus</name>
            <price>120.0</price>
        </product>
    </productCategory>
    ...
</productCategories>
```
* Sample call: 
[<address>/ultrashop/ws/products/categories](<address>/ultrashop/ws/products/categories)

### Get product category by id ###
* URL: <host.port>/appContext/ws/products/categories/{id} 
* Method: GET 
* Description: Get product category by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 2252 
* Response example: 
* * Content:

```
<productCategory>
    <category>
        <id>153</id>
        <name>Genti</name>
        <parent>151</parent>
    </category>
    <id>2252</id>
    <product>
        <id>203</id>
        <name>Lenovo Rucsac</name>
        <price>70.0</price>
    </product>
</productCategory>
```
* Sample call:
[<address>/ultrashop/ws/products/categories/2252](<address>/ultrashop/ws/products/categories/2252)

### Put product category ###
* URL: <host.port>/appContext/ws/products/categories
* Method: PUT
* Description: Put product category
* Request example: 
* * Content:

```
<productCategory>
    <category>
        <id>153</id>
        <name>Genti</name>
        <parent>151</parent>
    </category>
    <product>
        <id>203</id>
        <name>Lenovo Rucsac</name>
        <price>70.0</price>
    </product>
</productCategory>
```
* Sample call: 
[<address>ultrashop/ws/products/categories](<address>ultrashop/ws/products/categories)

### Post product category ###
* URL: <host.port>/appContext/ws/products/categories
* Method: POST
* Description: Post product category
* Request example: 
* * Content:

```
<productCategory>
    <category>
        <id>153</id>
        <name>Genti</name>
        <parent>151</parent>
    </category>
    <id>2252</id>
    <product>
        <id>203</id>
        <name>Lenovo Rucsac</name>
        <price>70.0</price>
    </product>
</productCategory>
```
* Sample call: 
[<address>ultrashop/ws/products/categories](<address>ultrashop/ws/products/categories)

### Delete product category ###
* URL: <host.port>/appContext/ws/products/categories
* Method: DELETE
* Description: Delete product category
* Request example: 
* * Content:

```
<productCategory>
    <category>
        <id>153</id>
        <name>Genti</name>
        <parent>151</parent>
    </category>
    <id>2252</id>
    <product>
        <id>203</id>
        <name>Lenovo Rucsac</name>
        <price>70.0</price>
    </product>
</productCategory>
```
* Sample call: 
[<address>ultrashop/ws/products/categories](<address>ultrashop/ws/products/categories)

## Product description ##

### Get products descriptions ###
* URL: <host.port>/appContext/ws/products/descriptions
* Method: GET 
* Description: Get products descriptions
* Response example: 
* * Content:

```
<productDescriptions>
    <productDescription>
        <description>Incepeti cu un mouse care se conecteaza imediat. Puteti ajunge rapid la foaia de calcul de care aveti nevoie si puteti defila prin ea cu precizie. Iar mouse-ul este atat de usor de utilizat si de confortabil, incat pare o continuare a mainii.</description>
        <id>303</id>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
    </productDescription>
    <productDescription>
        <description>Rucsacul Lenovo Simple Backpack este confectionat din nylon, material foarte rezistent si placut la atingere.</description>
        <id>305</id>
        <product>
            <id>203</id>
            <price>0.0</price>
        </product>
    </productDescription>
    ...
</productDescriptions>
```
* Sample call: 
[<address>/ultrashop/ws/products/descriptions](<address>/ultrashop/ws/products/descriptions)

### Get product description by id ###
* URL: <host.port>/appContext/ws/products/descriptions/{id} 
* Method: GET 
* Description: Get product description by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 303
* Response example: 
* * Content:

```
<productDescription>
    <description>Incepeti cu un mouse care se conecteaza imediat. Puteti ajunge rapid la foaia de calcul de care aveti nevoie si puteti defila prin ea cu precizie. Iar mouse-ul este atat de usor de utilizat si de confortabil, incat pare o continuare a mainii.</description>
    <id>303</id>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productDescription>
```
* Sample call:
[<address>/ultrashop/ws/products/descriptions/303](<address>/ultrashop/ws/products/descriptions/303)

### Put product description ###
* URL: <host.port>/appContext/ws/products/descriptions
* Method: PUT
* Description: Put product description
* Request example: 
* * Content:

```
<productDescription>
    <description>Incepeti cu un mouse care se conecteaza imediat. Puteti ajunge rapid la foaia de calcul de care aveti nevoie si puteti defila prin ea cu precizie. Iar mouse-ul este atat de usor de utilizat si de confortabil, incat pare o continuare a mainii.</description>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productDescription>
```
* Sample call: 
[<address>ultrashop/ws/products/descriptions](<address>ultrashop/ws/products/descriptions)

### Post product description ###
* URL: <host.port>/appContext/ws/products/descriptions
* Method: POST
* Description: Post product description
* Request example: 
* * Content:

```
<productDescription>
    <description>Veti aprecia modul in care acest mouse mobil wireless se potriveste in mana dvs. si cu stilul dvs. mobil de viata. </description>
    <id>303</id>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productDescription>
```
* Sample call: 
[<address>ultrashop/ws/products/descriptions](<address>ultrashop/ws/products/descriptions)

### Delete product description ###
* URL: <host.port>/appContext/ws/products/descriptions
* Method: DELETE
* Description: Delete product description
* Request example: 
* * Content:

```
<productDescription>
    <description>Incepeti cu un mouse care se conecteaza imediat. Puteti ajunge rapid la foaia de calcul de care aveti nevoie si puteti defila prin ea cu precizie. Iar mouse-ul este atat de usor de utilizat si de confortabil, incat pare o continuare a mainii.</description>
    <id>303</id>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productDescription>
```
* Sample call: 
[<address>ultrashop/ws/products/descriptions](<address>ultrashop/ws/products/descriptions)

## Product feature ##

### Get products features ###
* URL: <host.port>/appContext/ws/products/features
* Method: GET 
* Description: Get products features
* Response example: 
* * Content:

```
<productFeatures>
    <productFeature>
        <feature>
            <id>303</id>
            <name>Senzor</name>
            <parent>301</parent>
        </feature>
        <id>352</id>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <value>Optic</value>
    </productFeature>
    <productFeature>
        <feature>
            <id>302</id>
            <name>Tip</name>
            <parent>301</parent>
        </feature>
        <id>351</id>
        <product>
            <id>51</id>
            <name>Mouse Microsoft</name>
            <price>80.0</price>
        </product>
        <value>wireless</value>
    </productFeature>
    ...
</productFeatures>
```
* Sample call: 
[<address>/ultrashop/ws/products/features](<address>/ultrashop/ws/products/features)

### Get product feature by id ###
* URL: <host.port>/appContext/ws/products/features/{id} 
* Method: GET 
* Description: Get product feature by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 351
* Response example: 
* * Content:

```
<productFeature>
    <feature>
        <id>302</id>
        <name>Tip</name>
        <parent>301</parent>
    </feature>
    <id>351</id>
    <product>
        <id>51</id>
        <name>Mouse Microsoft</name>
        <price>80.0</price>
    </product>
    <value>wireless</value>
</productFeature>
```
* Sample call:
[<address>/ultrashop/ws/products/descriptions/303](<address>/ultrashop/ws/products/descriptions/303)

### Put product feature ###
* URL: <host.port>/appContext/ws/products/features
* Method: PUT
* Description: Put product feature
* Request example: 
* * Content:

```
<productFeature>
    <feature>
        <id>302</id>
        <name>Tip</name>
        <parent>301</parent>
    </feature>
    <product>
        <id>51</id>
        <name>Mouse Microsoft</name>
        <price>80.0</price>
    </product>
    <value>wireless</value>
</productFeature>
```
* Sample call: 
[<address>ultrashop/ws/products/features](<address>ultrashop/ws/products/features)

### Post product feature ###
* URL: <host.port>/appContext/ws/products/features
* Method: POST
* Description: Post product feature
* Request example: 
* * Content:

```
<productFeature>
    <feature>
        <id>302</id>
        <name>Tip</name>
        <parent>301</parent>
    </feature>
    <id>351</id>
    <product>
        <id>51</id>
        <name>Mouse Microsoft</name>
        <price>80.0</price>
    </product>
    <value>Fir</value>
</productFeature>
```
* Sample call: 
[<address>ultrashop/ws/products/features](<address>ultrashop/ws/products/features)

### Delete product feature ###
* URL: <host.port>/appContext/ws/products/features
* Method: DELETE
* Description: Delete product feature
* Request example: 
* * Content:

```
<productFeature>
    <feature>
        <id>302</id>
        <name>Tip</name>
        <parent>301</parent>
    </feature>
    <id>351</id>
    <product>
        <id>51</id>
        <name>Mouse Microsoft</name>
        <price>80.0</price>
    </product>
    <value>wireless</value>
</productFeature>
```
* Sample call: 
[<address>ultrashop/ws/products/features](<address>ultrashop/ws/products/features)

## Product image ##

### Get products images ###
* URL: <host.port>/appContext/ws/products/images
* Method: GET 
* Description: Get products images
* Response example: 
* * Content:

```
<productImageries>
    <productImagery>
        <id>402</id>
        <numberOfImages>4</numberOfImages>
        <product>
            <id>203</id>
            <price>0.0</price>
        </product>
    </productImagery>
    <productImagery>
        <id>401</id>
        <numberOfImages>5</numberOfImages>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
    </productImagery>
    ...
</productImageries>
```
* Sample call: 
[<address>/ultrashop/ws/products/images](<address>/ultrashop/ws/products/images)

### Get product image by id ###
* URL: <host.port>/appContext/ws/products/images/{id} 
* Method: GET 
* Description: Get product image by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 401
* Response example: 
* * Content:

```
<productImagery>
    <id>401</id>
    <numberOfImages>5</numberOfImages>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productImagery>
```
* Sample call:
[<address>/ultrashop/ws/products/images/401](<address>/ultrashop/ws/products/images/401)

### Put product image ###
* URL: <host.port>/appContext/ws/products/images
* Method: PUT
* Description: Put product image
* Request example: 
* * Content:

```
<productImagery>
    <numberOfImages>5</numberOfImages>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productImagery>
```
* Sample call: 
[<address>ultrashop/ws/products/images](<address>ultrashop/ws/products/images)

### Post product image ###
* URL: <host.port>/appContext/ws/products/images
* Method: POST
* Description: Post product image
* Request example: 
* * Content:

```
<productImagery>
    <id>401</id>
    <numberOfImages>7</numberOfImages>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productImagery>
```
* Sample call: 
[<address>ultrashop/ws/products/images](<address>ultrashop/ws/products/images)

### Delete product image ###
* URL: <host.port>/appContext/ws/products/images
* Method: DELETE
* Description: Delete product image
* Request example: 
* * Content:

```
<productImagery>
    <id>401</id>
    <numberOfImages>5</numberOfImages>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
</productImagery>
```
* Sample call: 
[<address>ultrashop/ws/products/images](<address>ultrashop/ws/products/images)

## Product presentation ##

### Get products presentations ###
* URL: <host.port>/appContext/ws/products/presentations
* Method: GET 
* Description: Get products presentations
* Response example: 
* * Content:

```
<productPresentations>
    <productPresentation>
        <description>Lasati nanodispozitivul de emisie-receptie conectat cand calatoriti sau stocati-l in interiorul mouse-ului.</description>
        <id>403</id>
        <imageSrc>m2.png</imageSrc>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <section>2</section>
        <title>Nanodispozitiv de emisie-receptie Plug-And-Go</title>
    </productPresentation>
    <productPresentation>
        <description>Profitati de BlueTrack Technology, care combina puterea optica cu precizia laser pentru o pozitionare remarcabila practic pe orice suprafata</description>
        <id>402</id>
        <imageSrc>m1.png</imageSrc>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <section>1</section>
        <title>BlueTrack Technology</title>
    </productPresentation>
    ...
</productPresentations>
```
* Sample call: 
[<address>/ultrashop/ws/products/presentations](<address>/ultrashop/ws/products/presentations)

### Get product presentation by id ###
* URL: <host.port>/appContext/ws/products/presentations/{id} 
* Method: GET 
* Description: Get product image by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 403
* Response example: 
* * Content:

```
<productPresentation>
    <description>Lasati nanodispozitivul de emisie-receptie conectat cand calatoriti sau stocati-l in interiorul mouse-ului.</description>
    <id>403</id>
    <imageSrc>m2.png</imageSrc>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <section>2</section>
    <title>Nanodispozitiv de emisie-receptie Plug-And-Go</title>
</productPresentation>
```
* Sample call:
[<address>/ultrashop/ws/products/presentations/403](<address>/ultrashop/ws/products/presentations/403)

### Put product presentation ###
* URL: <host.port>/appContext/ws/products/presentations
* Method: PUT
* Description: Put product presentation
* Request example: 
* * Content:

```
<productPresentation>
    <description>Lasati nanodispozitivul de emisie-receptie conectat cand calatoriti sau stocati-l in interiorul mouse-ului.</description>
    <imageSrc>m2.png</imageSrc>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <section>2</section>
    <title>Nanodispozitiv de emisie-receptie Plug-And-Go</title>
</productPresentation>
```
* Sample call: 
[<address>ultrashop/ws/products/presentations](<address>ultrashop/ws/products/presentations)

### Post product presentation ###
* URL: <host.port>/appContext/ws/products/presentations
* Method: POST
* Description: Post product presentation
* Request example: 
* * Content:

```
<productPresentation>
    <description>Utilizati mouse-ul pentru o perioada de pana la opt luni fara a fi necesar sa schimbati bateriile. Indicatorul de stare a bateriei va informeaza cand bateria este epuizata.</description>
    <id>403</id>
    <imageSrc>m3.png</imageSrc>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <section>3</section>
    <title>Durata de viata a bateriei de 8 luni</title>
</productPresentation>
```
* Sample call: 
[<address>ultrashop/ws/products/presentations](<address>ultrashop/ws/products/presentations)

### Delete product presentation ###
* URL: <host.port>/appContext/ws/products/presentations
* Method: DELETE
* Description: Delete product presentation
* Request example: 
* * Content:

```
<productPresentation>
    <description>Lasati nanodispozitivul de emisie-receptie conectat cand calatoriti sau stocati-l in interiorul mouse-ului.</description>
    <id>403</id>
    <imageSrc>m2.png</imageSrc>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <section>2</section>
    <title>Nanodispozitiv de emisie-receptie Plug-And-Go</title>
</productPresentation>
```
* Sample call: 
[<address>ultrashop/ws/products/presentations](<address>ultrashop/ws/products/presentations)

## Category ##

### Get categories ###
* URL: <host.port>/appContext/ws/categories
* Method: GET 
* Description: Get categories
* Response example: 
* * Content:

```
<categories>
    <category>
        <id>151</id>
        <name>Laptop</name>
    </category>
    <category>
        <id>153</id>
        <name>Genti</name>
        <parent>151</parent>
    </category>
    <category>
        <id>154</id>
        <name>Mouse</name>
        <parent>151</parent>
    </category>
    ...
</categories>
```
* Sample call: 
[<address>/ultrashop/ws/categories](<address>/ultrashop/ws/categories)

### Get category by id ###
* URL: <host.port>/appContext/ws/categories/{id} 
* Method: GET 
* Description: Get category by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 153
* Response example: 
* * Content:

```
<category>
    <id>153</id>
    <name>Genti</name>
    <parent>151</parent>
</category>
```
* Sample call:
[<address>/ultrashop/ws/categories/153](<address>/ultrashop/ws/categories/153)

### Put category ###
* URL: <host.port>/appContext/ws/categories
* Method: PUT
* Description: Put category
* Request example: 
* * Content:

```
<category>
    <name>Genti</name>
    <parent>151</parent>
</category>
```
* Sample call: 
[<address>ultrashop/ws/categories](<address>ultrashop/ws/categories)

### Post category ###
* URL: <host.port>/appContext/ws/categories
* Method: POST
* Description: Post category
* Request example: 
* * Content:

```
<category>
    <id>153</id>
    <name>HDD</name>
    <parent>151</parent>
</category>
```
* Sample call: 
[<address>ultrashop/ws/categories](<address>ultrashop/ws/categories)

### Delete category ###
* URL: <host.port>/appContext/ws/categories
* Method: DELETE
* Description: Delete category
* Request example: 
* * Content:

```
<category>
    <id>153</id>
    <name>Genti</name>
    <parent>151</parent>
</category>
```
* Sample call: 
[<address>ultrashop/ws/categories](<address>ultrashop/ws/categories)

## Feature ##

### Get features ###
* URL: <host.port>/appContext/ws/features
* Method: GET 
* Description: Get features
* Response example: 
* * Content:

```
<features>
    <feature>
        <id>303</id>
        <name>Senzor</name>
        <parent>301</parent>
    </feature>
    <feature>
        <id>301</id>
        <name>General</name>
    </feature>
    <feature>
        <id>302</id>
        <name>Tip</name>
        <parent>301</parent>
    </feature>
    ...
</features>
```
* Sample call: 
[<address>/ultrashop/ws/features](<address>/ultrashop/ws/features)

### Get feature by id ###
* URL: <host.port>/appContext/ws/features/{id} 
* Method: GET 
* Description: Get feature by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 303
* Response example: 
* * Content:

```
<feature>
    <id>303</id>
    <name>Senzor</name>
    <parent>301</parent>
</feature>
```
* Sample call:
[<address>/ultrashop/ws/features/303](<address>/ultrashop/ws/features/303)

### Put feature ###
* URL: <host.port>/appContext/ws/features
* Method: PUT
* Description: Put feature
* Request example: 
* * Content:

```
<feature>
    <name>Senzor</name>
    <parent>301</parent>
</feature>
```
* Sample call: 
[<address>ultrashop/ws/features](<address>ultrashop/ws/features)

### Post feature ###
* URL: <host.port>/appContext/ws/features
* Method: POST
* Description: Post feature
* Request example: 
* * Content:

```
<feature>
    <id>303</id>
    <name>Tip</name>
    <parent>301</parent>
</feature>
```
* Sample call: 
[<address>ultrashop/ws/features](<address>ultrashop/ws/features)

### Delete feature ###
* URL: <host.port>/appContext/ws/features
* Method: DELETE
* Description: Delete feature
* Request example: 
* * Content:

```
<feature>
    <id>303</id>
    <name>Senzor</name>
    <parent>301</parent>
</feature>
```
* Sample call: 
[<address>ultrashop/ws/features](<address>ultrashop/ws/features)

## Order ##

### Get orders ###
* URL: <host.port>/appContext/ws/orders
* Method: GET 
* Description: Get orders
* Response example: 
* * Content:

```
<orders>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Elena Doamna, nr 10</address>
            <email>sturzuandrei@yahoo.com</email>
            <firstname>Sturzu</firstname>
            <id>1</id>
            <lastname>Andrei</lastname>
            <phone>0711122233</phone>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </customer>
        <id>2</id>
        <notifyClient>YES</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>5</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>5</value>
            </entry>
        </products>
        <quantum>3300.0</quantum>
        <status>DELIVERED</status>
        <oDate>2015-04-08T00:00:00+03:00</oDate>
    </order>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Delfinarului, nr 37</address>
            <email>popovicibogdan@yahoo.com</email>
            <firstname>Popovici</firstname>
            <id>2</id>
            <lastname>Bogdan</lastname>
            <phone>0799223311</phone>
            <user>
                <email>sanduirina@yahoo.com</email>
                <firsname>Sandu</firsname>
                <id>2</id>
                <lastname>Irina</lastname>
                <password>saniri</password>
            </user>
        </customer>
        <id>1</id>
        <notifyClient>NO</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
        <quantum>2200.0</quantum>
        <status>PLACED</status>
        <oDate>2015-04-13T00:00:00+03:00</oDate>
    </order>
    ...
</orders>
```
* Sample call: 
[<address>/ultrashop/ws/orders](<address>/ultrashop/ws/orders)

### Get order by id ###
* URL: <host.port>/appContext/ws/orders/{id} 
* Method: GET 
* Description: Get order by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<order>
    <card>
        <cardexpire>12/18</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>5555666677778888</cardnumber>
        <cardserial>789</cardserial>
        <id>2</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
    <customer>
        <address>Iasi, str Delfinarului, nr 37</address>
        <email>popovicibogdan@yahoo.com</email>
        <firstname>Popovici</firstname>
        <id>2</id>
        <lastname>Bogdan</lastname>
        <phone>0799223311</phone>
        <user>
            <email>sanduirina@yahoo.com</email>
            <firsname>Sandu</firsname>
            <id>2</id>
            <lastname>Irina</lastname>
            <password>saniri</password>
        </user>
    </customer>
    <id>1</id>
    <notifyClient>NO</notifyClient>
    <paymentMethod>CARD</paymentMethod>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
    <quantum>2200.0</quantum>
    <status>PLACED</status>
    <oDate>2015-04-13T00:00:00+03:00</oDate>
</order>
```
* Sample call:
[<address>/ultrashop/ws/orders/1](<address>/ultrashop/ws/orders/1)

### Put order ###
* URL: <host.port>/appContext/ws/orders
* Method: PUT
* Description: Put order
* Request example: 
* * Content:

```
<order>
    <card>
        <cardexpire>12/18</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>5555666677778888</cardnumber>
        <cardserial>789</cardserial>
        <id>2</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
    <customer>
        <address>Iasi, str Delfinarului, nr 37</address>
        <email>popovicibogdan@yahoo.com</email>
        <firstname>Popovici</firstname>
        <id>2</id>
        <lastname>Bogdan</lastname>
        <phone>0799223311</phone>
        <user>
            <email>sanduirina@yahoo.com</email>
            <firsname>Sandu</firsname>
            <id>2</id>
            <lastname>Irina</lastname>
            <password>saniri</password>
        </user>
    </customer>
    <paymentMethod>CARD</paymentMethod>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
</order>
```
* Sample call: 
[<address>ultrashop/ws/orders](<address>ultrashop/ws/orders)

### Post order ###
* URL: <host.port>/appContext/ws/orders
* Method: POST
* Description: Post order
* Request example: 
* * Content:

```
<order>
    <card>
        <cardexpire>12/18</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>5555666677778888</cardnumber>
        <cardserial>789</cardserial>
        <id>2</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
    <customer>
        <address>Iasi, str Elena Doamna, nr 10</address>
        <email>sturzuandrei@yahoo.com</email>
        <firstname>Sturzu</firstname>
        <id>1</id>
        <lastname>Andrei</lastname>
        <phone>0711122233</phone>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </customer>
    <id>1</id>
    <notifyClient>NO</notifyClient>
    <paymentMethod>CARD</paymentMethod>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
    <quantum>2200.0</quantum>
    <status>PLACED</status>
    <oDate>2015-04-13T00:00:00+03:00</oDate>
</order>
```
* Sample call: 
[<address>ultrashop/ws/orders](<address>ultrashop/ws/orders)

### Delete order ###
* URL: <host.port>/appContext/ws/orders
* Method: DELETE
* Description: Delete order
* Request example: 
* * Content:

```
<order>
    <card>
        <cardexpire>12/18</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>5555666677778888</cardnumber>
        <cardserial>789</cardserial>
        <id>2</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
    <customer>
        <address>Iasi, str Delfinarului, nr 37</address>
        <email>popovicibogdan@yahoo.com</email>
        <firstname>Popovici</firstname>
        <id>2</id>
        <lastname>Bogdan</lastname>
        <phone>0799223311</phone>
        <user>
            <email>sanduirina@yahoo.com</email>
            <firsname>Sandu</firsname>
            <id>2</id>
            <lastname>Irina</lastname>
            <password>saniri</password>
        </user>
    </customer>
    <id>1</id>
    <notifyClient>NO</notifyClient>
    <paymentMethod>CARD</paymentMethod>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
    <quantum>2200.0</quantum>
    <status>PLACED</status>
    <oDate>2015-04-13T00:00:00+03:00</oDate>
</order>
```
* Sample call: 
[<address>ultrashop/ws/orders](<address>ultrashop/ws/orders)

## Order stock ##

### Get orders stocks ###
* URL: <host.port>/appContext/ws/orders/stocks
* Method: GET 
* Description: Get orders stocks
* Response example: 
* * Content:

```
<deliveryStocks>
    <deliveryStock>
        <deliveryMethod>MAIL</deliveryMethod>
        <id>1</id>
        <order>
            <card>
                <cardexpire>12/18</cardexpire>
                <cardname>SANDU IRINA</cardname>
                <cardnumber>5555666677778888</cardnumber>
                <cardserial>789</cardserial>
                <id>2</id>
                <user>
                    <email>popovicibogdan@yahoo.com</email>
                    <firsname>Popovici</firsname>
                    <id>1</id>
                    <lastname>Bogdan</lastname>
                    <password>popbog</password>
                </user>
            </card>
            <customer>
                <address>Iasi, str Delfinarului, nr 37</address>
                <email>popovicibogdan@yahoo.com</email>
                <firstname>Popovici</firstname>
                <id>2</id>
                <lastname>Bogdan</lastname>
                <phone>0799223311</phone>
                <user>
                    <email>sanduirina@yahoo.com</email>
                    <firsname>Sandu</firsname>
                    <id>2</id>
                    <lastname>Irina</lastname>
                    <password>saniri</password>
                </user>
            </customer>
            <id>1</id>
            <notifyClient>NO</notifyClient>
            <paymentMethod>CARD</paymentMethod>
            <products>
                <entry>
                    <key>
                        <id>101</id>
                        <name>Mouse Logitech</name>
                        <price>170.0</price>
                    </key>
                    <value>3</value>
                </entry>
                <entry>
                    <key>
                        <id>203</id>
                        <name>Lenovo Rucsac</name>
                        <price>70.0</price>
                    </key>
                    <value>3</value>
                </entry>
            </products>
            <quantum>2200.0</quantum>
            <status>PLACED</status>
            <oDate>2015-04-13T00:00:00+03:00</oDate>
        </order>
        <productGuarantee>
            <id>1</id>
            <numberOfMonths>24</numberOfMonths>
            <product>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </product>
            <serial>qwer123qwer123</serial>
        </productGuarantee>
        <productGuarantee>
            <id>2</id>
            <numberOfMonths>12</numberOfMonths>
            <product>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </product>
            <serial>asdf123asdf</serial>
        </productGuarantee>
        <products>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
    </deliveryStock>
    <deliveryStock>
        <deliveryMethod>CURRIER</deliveryMethod>
        <id>2</id>
        <order>
            <card>
                <cardexpire>12/18</cardexpire>
                <cardname>SANDU IRINA</cardname>
                <cardnumber>5555666677778888</cardnumber>
                <cardserial>789</cardserial>
                <id>2</id>
                <user>
                    <email>popovicibogdan@yahoo.com</email>
                    <firsname>Popovici</firsname>
                    <id>1</id>
                    <lastname>Bogdan</lastname>
                    <password>popbog</password>
                </user>
            </card>
            <customer>
                <address>Iasi, str Elena Doamna, nr 10</address>
                <email>sturzuandrei@yahoo.com</email>
                <firstname>Sturzu</firstname>
                <id>1</id>
                <lastname>Andrei</lastname>
                <phone>0711122233</phone>
                <user>
                    <email>popovicibogdan@yahoo.com</email>
                    <firsname>Popovici</firsname>
                    <id>1</id>
                    <lastname>Bogdan</lastname>
                    <password>popbog</password>
                </user>
            </customer>
            <id>2</id>
            <notifyClient>YES</notifyClient>
            <paymentMethod>CARD</paymentMethod>
            <products>
                <entry>
                    <key>
                        <id>101</id>
                        <name>Mouse Logitech</name>
                        <price>170.0</price>
                    </key>
                    <value>5</value>
                </entry>
                <entry>
                    <key>
                        <id>203</id>
                        <name>Lenovo Rucsac</name>
                        <price>70.0</price>
                    </key>
                    <value>5</value>
                </entry>
            </products>
            <quantum>3300.0</quantum>
            <status>DELIVERED</status>
            <oDate>2015-04-08T00:00:00+03:00</oDate>
        </order>
        <productGuarantee>
            <id>3</id>
            <numberOfMonths>24</numberOfMonths>
            <product>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </product>
            <serial>zxcv1234Zxzc213</serial>
        </productGuarantee>
        <productGuarantee>
            <id>4</id>
            <numberOfMonths>12</numberOfMonths>
            <product>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </product>
            <serial>wqewqew123qweqe123</serial>
        </productGuarantee>
        <products>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>5</value>
            </entry>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>5</value>
            </entry>
        </products>
    </deliveryStock>
    ...
</deliveryStocks>
```
* Sample call: 
[<address>/ultrashop/ws/orders/stocks](<address>/ultrashop/ws/orders/stocks)

### Get order stock by id ###
* URL: <host.port>/appContext/ws/orders/stocks/{id} 
* Method: GET 
* Description: Get order stock by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<deliveryStock>
    <deliveryMethod>MAIL</deliveryMethod>
    <id>1</id>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Delfinarului, nr 37</address>
            <email>popovicibogdan@yahoo.com</email>
            <firstname>Popovici</firstname>
            <id>2</id>
            <lastname>Bogdan</lastname>
            <phone>0799223311</phone>
            <user>
                <email>sanduirina@yahoo.com</email>
                <firsname>Sandu</firsname>
                <id>2</id>
                <lastname>Irina</lastname>
                <password>saniri</password>
            </user>
        </customer>
        <id>1</id>
        <notifyClient>NO</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
        <quantum>2200.0</quantum>
        <status>PLACED</status>
        <oDate>2015-04-13T00:00:00+03:00</oDate>
    </order>
    <productGuarantee>
        <id>1</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>qwer123qwer123</serial>
    </productGuarantee>
    <productGuarantee>
        <id>2</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>asdf123asdf</serial>
    </productGuarantee>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
</deliveryStock>
```
* Sample call:
[<address>/ultrashop/ws/orders/stocks/1](<address>/ultrashop/ws/orders/stocks/1)

### Put order stock ###
* URL: <host.port>/appContext/ws/orders/stocks
* Method: PUT
* Description: Put order stock
* Request example: 
* * Content:

```
<deliveryStock>
    <deliveryMethod>MAIL</deliveryMethod>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Delfinarului, nr 37</address>
            <email>popovicibogdan@yahoo.com</email>
            <firstname>Popovici</firstname>
            <id>2</id>
            <lastname>Bogdan</lastname>
            <phone>0799223311</phone>
            <user>
                <email>sanduirina@yahoo.com</email>
                <firsname>Sandu</firsname>
                <id>2</id>
                <lastname>Irina</lastname>
                <password>saniri</password>
            </user>
        </customer>
        <id>1</id>
        <notifyClient>NO</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
        <quantum>2200.0</quantum>
        <status>PLACED</status>
        <oDate>2015-04-13T00:00:00+03:00</oDate>
    </order>
    <productGuarantee>
        <id>1</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>qwer123qwer123</serial>
    </productGuarantee>
    <productGuarantee>
        <id>2</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>asdf123asdf</serial>
    </productGuarantee>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
</deliveryStock>
```
* Sample call: 
[<address>ultrashop/ws/orders/stocks](<address>ultrashop/ws/orders/stocks)

### Post order stock ###
* URL: <host.port>/appContext/ws/orders/stocks
* Method: POST
* Description: Post order stock
* Request example: 
* * Content:

```
<deliveryStock>
    <deliveryMethod>CURRIER</deliveryMethod>
    <id>1</id>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Delfinarului, nr 37</address>
            <email>popovicibogdan@yahoo.com</email>
            <firstname>Popovici</firstname>
            <id>2</id>
            <lastname>Bogdan</lastname>
            <phone>0799223311</phone>
            <user>
                <email>sanduirina@yahoo.com</email>
                <firsname>Sandu</firsname>
                <id>2</id>
                <lastname>Irina</lastname>
                <password>saniri</password>
            </user>
        </customer>
        <id>1</id>
        <notifyClient>NO</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
        <quantum>2200.0</quantum>
        <status>PLACED</status>
        <oDate>2015-04-13T00:00:00+03:00</oDate>
    </order>
    <productGuarantee>
        <id>1</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>qwer123qwer123</serial>
    </productGuarantee>
    <productGuarantee>
        <id>2</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>asdf123asdf</serial>
    </productGuarantee>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
</deliveryStock>
```
* Sample call: 
[<address>ultrashop/ws/orders/stocks](<address>ultrashop/ws/orders/stocks)

### Delete order stock ###
* URL: <host.port>/appContext/ws/orders/stocks
* Method: DELETE
* Description: Delete order stock
* Request example: 
* * Content:

```
<deliveryStock>
    <deliveryMethod>MAIL</deliveryMethod>
    <id>1</id>
    <order>
        <card>
            <cardexpire>12/18</cardexpire>
            <cardname>SANDU IRINA</cardname>
            <cardnumber>5555666677778888</cardnumber>
            <cardserial>789</cardserial>
            <id>2</id>
            <user>
                <email>popovicibogdan@yahoo.com</email>
                <firsname>Popovici</firsname>
                <id>1</id>
                <lastname>Bogdan</lastname>
                <password>popbog</password>
            </user>
        </card>
        <customer>
            <address>Iasi, str Delfinarului, nr 37</address>
            <email>popovicibogdan@yahoo.com</email>
            <firstname>Popovici</firstname>
            <id>2</id>
            <lastname>Bogdan</lastname>
            <phone>0799223311</phone>
            <user>
                <email>sanduirina@yahoo.com</email>
                <firsname>Sandu</firsname>
                <id>2</id>
                <lastname>Irina</lastname>
                <password>saniri</password>
            </user>
        </customer>
        <id>1</id>
        <notifyClient>NO</notifyClient>
        <paymentMethod>CARD</paymentMethod>
        <products>
            <entry>
                <key>
                    <id>203</id>
                    <name>Lenovo Rucsac</name>
                    <price>70.0</price>
                </key>
                <value>3</value>
            </entry>
            <entry>
                <key>
                    <id>101</id>
                    <name>Mouse Logitech</name>
                    <price>170.0</price>
                </key>
                <value>3</value>
            </entry>
        </products>
        <quantum>2200.0</quantum>
        <status>PLACED</status>
        <oDate>2015-04-13T00:00:00+03:00</oDate>
    </order>
    <productGuarantee>
        <id>1</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>qwer123qwer123</serial>
    </productGuarantee>
    <productGuarantee>
        <id>2</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>asdf123asdf</serial>
    </productGuarantee>
    <products>
        <entry>
            <key>
                <id>203</id>
                <name>Lenovo Rucsac</name>
                <price>70.0</price>
            </key>
            <value>3</value>
        </entry>
        <entry>
            <key>
                <id>101</id>
                <name>Mouse Logitech</name>
                <price>170.0</price>
            </key>
            <value>3</value>
        </entry>
    </products>
</deliveryStock>
```
* Sample call: 
[<address>ultrashop/ws/orders/stocks](<address>ultrashop/ws/orders/stocks)

## Order guarantee ##

### Get orders guarantees ###
* URL: <host.port>/appContext/ws/orders/guarantees
* Method: GET 
* Description: Get orders guarantees
* Response example: 
* * Content:

```
<productGuarantees>
    <productGuarantee>
        <id>1</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>qwer123qwer123</serial>
    </productGuarantee>
    <productGuarantee>
        <id>2</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>asdf123asdf</serial>
    </productGuarantee>
    <productGuarantee>
        <id>3</id>
        <numberOfMonths>24</numberOfMonths>
        <product>
            <id>101</id>
            <name>Mouse Logitech</name>
            <price>170.0</price>
        </product>
        <serial>zxcv1234Zxzc213</serial>
    </productGuarantee>
    <productGuarantee>
        <id>4</id>
        <numberOfMonths>12</numberOfMonths>
        <product>
            <id>203</id>
            <name>Lenovo Rucsac</name>
            <price>70.0</price>
        </product>
        <serial>wqewqew123qweqe123</serial>
    </productGuarantee>
    ...
</productGuarantees>
```
* Sample call: 
[<address>/ultrashop/ws/orders/guarantees](<address>/ultrashop/ws/orders/guarantees)

### Get order guarantee by id ###
* URL: <host.port>/appContext/ws/orders/guarantees/{id} 
* Method: GET 
* Description: Get order guarantee by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<productGuarantee>
    <id>1</id>
    <numberOfMonths>24</numberOfMonths>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <serial>qwer123qwer123</serial>
</productGuarantee>
```
* Sample call:
[<address>/ultrashop/ws/orders/guarantees/...](<address>/ultrashop/ws/orders/guarantees/...)

### Put order guarantee ###
* URL: <host.port>/appContext/ws/orders/guarantees
* Method: PUT
* Description: Put order guarantee
* Request example: 
* * Content:

```
<productGuarantee>
    <numberOfMonths>24</numberOfMonths>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <serial>qwer123qwer123</serial>
</productGuarantee>
```
* Sample call: 
[<address>ultrashop/ws/orders/guarantees](<address>ultrashop/ws/orders/guarantees)

### Post order guarantee ###
* URL: <host.port>/appContext/ws/orders/guarantees
* Method: POST
* Description: Post order guarantee
* Request example: 
* * Content:

```
<productGuarantee>
    <id>1</id>
    <numberOfMonths>36</numberOfMonths>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <serial>qwer123qwer777</serial>
</productGuarantee>
```
* Sample call: 
[<address>ultrashop/ws/orders/guarantees](<address>ultrashop/ws/orders/guarantees)

### Delete order guarantee ###
* URL: <host.port>/appContext/ws/orders/guarantees
* Method: DELETE
* Description: Delete order guarantee
* Request example: 
* * Content:

```
<productGuarantee>
    <id>1</id>
    <numberOfMonths>24</numberOfMonths>
    <product>
        <id>101</id>
        <name>Mouse Logitech</name>
        <price>170.0</price>
    </product>
    <serial>qwer123qwer123</serial>
</productGuarantee>
```
* Sample call: 
[<address>ultrashop/ws/orders/guarantees](<address>ultrashop/ws/orders/guarantees)

## User ##

### Get users ###
* URL: <host.port>/appContext/ws/users
* Method: GET 
* Description: Get users
* Response example: 
* * Content:

```
<users>
    <user>
        <email>sanduirina@yahoo.com</email>
        <firsname>Sandu</firsname>
        <id>2</id>
        <lastname>Irina</lastname>
        <password>saniri</password>
    </user>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</users>
```
* Sample call: 
[<address>/ultrashop/ws/users](<address>/ultrashop/ws/users)

### Get user by id ###
* URL: <host.port>/appContext/ws/users/{id} 
* Method: GET 
* Description: Get user by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<user>
    <email>popovicibogdan@yahoo.com</email>
    <firsname>Popovici</firsname>
    <id>1</id>
    <lastname>Bogdan</lastname>
    <password>popbog</password>
</user>
```
* Sample call:
[<address>/ultrashop/ws/users/1](<address>/ultrashop/ws/users/1)

### Put user ###
* URL: <host.port>/appContext/ws/users
* Method: PUT
* Description: Put user
* Request example: 
* * Content:

```
<user>
    <email>popovicibogdan@yahoo.com</email>
    <firsname>Popovici</firsname>
    <lastname>Bogdan</lastname>
    <password>popbog</password>
</user>
```
* Sample call: 
[<address>ultrashop/ws/users](<address>ultrashop/ws/users)

### Post user ###
* URL: <host.port>/appContext/ws/users
* Method: POST
* Description: Post users
* Request example: 
* * Content:

```
<user>
    <email>popovicibogdan@yahoo.com</email>
    <firsname>Popovici</firsname>
    <id>1</id>
    <lastname>Bogdan</lastname>
    <password>newpopbog</password>
</user>
```
* Sample call: 
[<address>ultrashop/ws/users](<address>ultrashop/ws/users)

### Delete user ###
* URL: <host.port>/appContext/ws/users
* Method: DELETE
* Description: Delete user
* Request example: 
* * Content:

```
<user>
    <email>popovicibogdan@yahoo.com</email>
    <firsname>Popovici</firsname>
    <id>1</id>
    <lastname>Bogdan</lastname>
    <password>popbog</password>
</user>
```
* Sample call: 
[<address>ultrashop/ws/users](<address>ultrashop/ws/users)

## User Authority ##

### Get users authorities ###
* URL: <host.port>/appContext/ws/users/authorities
* Method: GET 
* Description: Get users authorities
* Response example: 
* * Content:

```
<authorities>
    <authority>
        <id>1</id>
        <role>ADMIN</role>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </authority>
    <authority>
        <id>2</id>
        <role>OPERATOR</role>
        <user>
            <email>sanduirina@yahoo.com</email>
            <firsname>Sandu</firsname>
            <id>2</id>
            <lastname>Irina</lastname>
            <password>saniri</password>
        </user>
    </authority>
</authorities>
```
* Sample call: 
[<address>/ultrashop/ws/users/authorities](<address>/ultrashop/ws/users/authorities)

### Get user authority by id ###
* URL: <host.port>/appContext/ws/users//authorities/{id} 
* Method: GET 
* Description: Get user authority by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<authority>
    <id>1</id>
    <role>ADMIN</role>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</authority>
```
* Sample call:
[<address>/ultrashop/ws/users/authorities/...](<address>/ultrashop/ws/users/authorities/1)

### Put user authority ###
* URL: <host.port>/appContext/ws/users/authorities
* Method: PUT
* Description: Put user authority
* Request example: 
* * Content:

```
<authority>
    <role>ADMIN</role>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</authority>
```
* Sample call: 
[<address>ultrashop/ws/users/authorities](<address>ultrashop/ws/users/authorities)

### Post user authority ###
* URL: <host.port>/appContext/ws/users/authorities
* Method: POST
* Description: Post users authority
* Request example: 
* * Content:

```
<authority>
    <id>1</id>
    <role>OPERATOR</role>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</authority>
```
* Sample call: 
[<address>ultrashop/ws/users/authorities](<address>ultrashop/ws/users/authorities)

### Delete user authority ###
* URL: <host.port>/appContext/ws/users/authorities
* Method: DELETE
* Description: Delete user authority
* Request example: 
* * Content:

```
<authority>
    <id>1</id>
    <role>ADMIN</role>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</authority>
```
* Sample call: 
[<address>ultrashop/ws/users/authorities](<address>ultrashop/ws/users/authorities)

## Customer ##

### Get customers ###
* URL: <host.port>/appContext/ws/users/customers
* Method: GET 
* Description: Get customers
* Response example: 
* * Content:

```
<customers>
    <customer>
        <address>Iasi, str Elena Doamna, nr 10</address>
        <email>sturzuandrei@yahoo.com</email>
        <firstname>Sturzu</firstname>
        <id>1</id>
        <lastname>Andrei</lastname>
        <phone>0711122233</phone>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </customer>
    <customer>
        <address>Iasi, str Delfinarului, nr 37</address>
        <email>popovicibogdan@yahoo.com</email>
        <firstname>Popovici</firstname>
        <id>2</id>
        <lastname>Bogdan</lastname>
        <phone>0799223311</phone>
        <user>
            <email>sanduirina@yahoo.com</email>
            <firsname>Sandu</firsname>
            <id>2</id>
            <lastname>Irina</lastname>
            <password>saniri</password>
        </user>
    </customer>
</customers>
```
* Sample call: 
[<address>/ultrashop/ws/users/customers](<address>/ultrashop/ws/users/customers)

### Get customer by id ###
* URL: <host.port>/appContext/ws/users/customers/{id} 
* Method: GET 
* Description: Get customer by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<customer>
    <address>Iasi, str Elena Doamna, nr 10</address>
    <email>sturzuandrei@yahoo.com</email>
    <firstname>Sturzu</firstname>
    <id>1</id>
    <lastname>Andrei</lastname>
    <phone>0711122233</phone>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</customer>
```
* Sample call:
[<address>/ultrashop/ws/users/customers/1](<address>/ultrashop/ws/users/customers/1)

### Put customer ###
* URL: <host.port>/appContext/ws/users/customers
* Method: PUT
* Description: Put customer
* Request example: 
* * Content:

```
<customer>
    <address>Iasi, str Elena Doamna, nr 10</address>
    <email>sturzuandrei@yahoo.com</email>
    <firstname>Sturzu</firstname>
    <lastname>Andrei</lastname>
    <phone>0711122233</phone>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</customer>
```
* Sample call: 
[<address>ultrashop/ws/users/customers](<address>ultrashop/ws/users/customers)

### Post customer ###
* URL: <host.port>/appContext/ws/users/customers
* Method: POST
* Description: Post customer
* Request example: 
* * Content:

```
<customer>
    <address>Iasi, str Cetatuia, nr 33</address>
    <email>sturzuandrei@yahoo.com</email>
    <firstname>Sturzu</firstname>
    <id>1</id>
    <lastname>Andrei</lastname>
    <phone>0733377266</phone>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</customer>
```
* Sample call: 
[<address>ultrashop/ws/users/customers](<address>ultrashop/ws/users/customers)

### Delete customer ###
* URL: <host.port>/appContext/ws/users/customers
* Method: DELETE
* Description: Delete customer
* Request example: 
* * Content:

```
<customer>
    <address>Iasi, str Elena Doamna, nr 10</address>
    <email>sturzuandrei@yahoo.com</email>
    <firstname>Sturzu</firstname>
    <id>1</id>
    <lastname>Andrei</lastname>
    <phone>0711122233</phone>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</customer>
```
* Sample call: 
[<address>ultrashop/ws/users/customers](<address>ultrashop/ws/users/customers)

## Card ##

### Get cards ###
* URL: <host.port>/appContext/ws/users/cards
* Method: GET 
* Description: Get cards
* Response example: 
* * Content:

```
<cards>
    <card>
        <cardexpire>03/19</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>1111222233334444</cardnumber>
        <cardserial>123</cardserial>
        <id>1</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
    <card>
        <cardexpire>12/18</cardexpire>
        <cardname>SANDU IRINA</cardname>
        <cardnumber>5555666677778888</cardnumber>
        <cardserial>789</cardserial>
        <id>2</id>
        <user>
            <email>popovicibogdan@yahoo.com</email>
            <firsname>Popovici</firsname>
            <id>1</id>
            <lastname>Bogdan</lastname>
            <password>popbog</password>
        </user>
    </card>
</cards>
```
* Sample call: 
[<address>/ultrashop/ws/users/cards](<address>/ultrashop/ws/users/cards)

### Get card  by id ###
* URL: <host.port>/appContext/ws/users/cards/{id} 
* Method: GET 
* Description: Get card by id 
* URL params: 
* * Required: id = [integer]
* * Example: id = 1
* Response example: 
* * Content:

```
<card>
    <cardexpire>03/19</cardexpire>
    <cardname>SANDU IRINA</cardname>
    <cardnumber>1111222233334444</cardnumber>
    <cardserial>123</cardserial>
    <id>1</id>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</card>
```
* Sample call:
[<address>/ultrashop/ws/users/cards/1](<address>/ultrashop/ws/users/cards/1)

### Put card ###
* URL: <host.port>/appContext/ws/users/cards
* Method: PUT
* Description: Put card
* Request example: 
* * Content:

```
<card>
    <cardexpire>03/19</cardexpire>
    <cardname>SANDU IRINA</cardname>
    <cardnumber>1111222233334444</cardnumber>
    <cardserial>123</cardserial>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</card>
```
* Sample call: 
[<address>ultrashop/ws/users/cards](<address>ultrashop/ws/users/cards)

### Post card ###
* URL: <host.port>/appContext/ws/users/cards
* Method: POST
* Description: Post card
* Request example: 
* * Content:

```
<card>
    <cardexpire>03/19</cardexpire>
    <cardname>SANDU IRINA ELENA</cardname>
    <cardnumber>1111222233334444</cardnumber>
    <cardserial>123</cardserial>
    <id>1</id>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</card>
```
* Sample call: 
[<address>ultrashop/ws/users/cards](<address>ultrashop/ws/users/cards)

### Delete card ###
* URL: <host.port>/appContext/ws/users/cards
* Method: DELETE
* Description: Delete card
* Request example: 
* * Content:

```
<card>
    <cardexpire>03/19</cardexpire>
    <cardname>SANDU IRINA</cardname>
    <cardnumber>1111222233334444</cardnumber>
    <cardserial>123</cardserial>
    <id>1</id>
    <user>
        <email>popovicibogdan@yahoo.com</email>
        <firsname>Popovici</firsname>
        <id>1</id>
        <lastname>Bogdan</lastname>
        <password>popbog</password>
    </user>
</card>
```
* Sample call: 
[<address>ultrashop/ws/users/cards](<address>ultrashop/ws/users/cards)