- [Overview](#overview)
- [Resources](#resources)
  - [Authorities](#authorities)
    - [Get authorities by username](#get-authorities-by-username)
    - [Get authorities](#get-authorities)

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
<user>
	<i1</id>
	<username>admin</username>
	<token>172eee54aa664e9dd0536b063796e54e</token>
	<usersalt>123</usersalt>
</user>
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
<users>
     <user>
          <i1</id>
          <username>admin</username>
          <token>172eee54aa664e9dd0536b063796e54e</token>
          <usersalt>123</usersalt>
     </user>
............
<users>
```

   * Sample call:
   [<address>suppliercenter/ws/resources/authorities](<address>suppliercenter/ws/resources/authorities)