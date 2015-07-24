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
	<id>1</id>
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
<product>
	<id>11</id>
	<name>telefon</name>
	<price>3321</price>
	<supplier>
		<id>51</id>
		<name>samsung</name>
		<email>sam@samsung.com</email>
		<contactDetails>samsung cont</contactDetails>
		<active>true</active>
	</supplier>
</product>
```
     * Sample call: 
  [<address>suppliercenter/ws/resources/products](<address>suppliercenter/ws/resources/products)