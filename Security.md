<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Overview](#overview)
  - [Config-File](#config-file)
    - [applicationContext.xml](#applicationcontextxml)
    - [web.xml](#webxml)
  - [Spring Security](#spring-security)
    - [Filter Overview](#filter-overview)
    - [Authentication](#authentication)
      - [Internal (database)](#internal-database)
      - [Token authentication](#token-authentication)
      - [Open ID](#open-id)
      - [LDAP](#ldap)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[TOC]
# Overview #
This document describes the spring security provided by the application showroom.
## Config-File ##
### applicationContext.xml ###

```
<security:http pattern="/ws/resources/**" entry-point-ref="restAuthenticationEntryPoint"
	use-expressions="true" auto-config="false" create-session="stateless">
		<security:custom-filter ref="authenticationTokenProcessingFilter"
			position="FORM_LOGIN_FILTER" />
		<security:intercept-url pattern="/ws/resources/**"
			access="isAuthenticated()" />
		<security:logout />
	</security:http>

	<bean class="com.pentalog.sr.filter.TokenAuthenticationFilter"
		id="authenticationTokenProcessingFilter">
		<constructor-arg type="java.lang.String">
			<value>/ws/resources/**</value>
		</constructor-arg>
	</bean> 

    <security:http auto-config="true" >
        <security:intercept-url pattern="/orders" access="ROLE_ADMIN, ROLE_OPERATOR" />
        <security:intercept-url pattern="/supplies" access="ROLE_ADMIN, ROLE_OPERATOR" />
        <security:intercept-url pattern="/products" access="ROLE_USER, ROLE_ADMIN, ROLE_OPERATOR" />
        <security:intercept-url pattern="/search" access="ROLE_USER, ROLE_ADMIN, ROLE_OPERATOR" />
        
        <security:form-login authentication-failure-url="/pages/errorPage.xhtml"/>

		<security:openid-login login-page="/pages/login.xhtml"
			authentication-failure-url="/pages/errorPage.xhtml" 
			user-service-ref="userOpenIdDetailsService"
			always-use-default-target="true" default-target-url="/pages/products.xhtml">
			<security:attribute-exchange>
				<security:openid-attribute name="email"
					type="http://axschema.org/contact/email" required="true" />
				<security:openid-attribute name="oiContactEmail"
					type="http://schema.openid.net/contact/email" required="true" />
				<security:openid-attribute name="firstname"
					type="http://axschema.org/namePerson/first" required="true" />
				<security:openid-attribute name="lastname"
					type="http://axschema.org/namePerson/last" required="true" />
			</security:attribute-exchange>
		</security:openid-login>
    
        <security:logout logout-success-url="/products" delete-cookies="jsessionid" invalidate-session="true"/>
    </security:http>

	<bean id="encoder" class="org.springframework.security.crypto.password.StandardPasswordEncoder" />
	
    <security:authentication-manager>
   		 <security:authentication-provider
			ref="customAuthenticationProvider" />	
        <security:authentication-provider >
            <security:jdbc-user-service data-source-ref="dataSource" />
            <security:password-encoder ref="encoder" />
        </security:authentication-provider>   
    </security:authentication-manager>
    
    <bean id="adAuthenticationProvider"
		class="org.springframework.security.ldap.authentication.ad.ActiveDirectoryLdapAuthenticationProvider">
		<constructor-arg value="pentalog.com" />
		<constructor-arg value="ldap://pentalog.com:389/" />
	</bean>
	
	<bean id="userOpenIdDetailsService" name="userOpenIdAuthenticationProvider" class="com.pentalog.sr.security.AuthenticationWithOpenId">
  	  <constructor-arg index="0" ref="userService"/>
  	  <constructor-arg index="1" ref="authoritiesService" />
  	  <constructor-arg index="2" ref="normalizedOpenIdAttributesBuilder"/>
	</bean>        

	<bean id="normalizedOpenIdAttributesBuilder" class="com.pentalog.sr.security.NormalizedOpenIdAttributesBuilder">
	    <property name="emailAddressAttributeNames">
	        <set value-type="java.lang.String">
	            <value type="java.lang.String">email</value>
	        </set>
	    </property>
	</bean>
		
<security:global-method-security jsr250-annotations="enabled" pre-post-annotations="enabled" secured-annotations="enabled" />
```

### web.xml ###

```
<filter>
        <filter-name>springSecurityFilterChain</filter-name>
        <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
 
<filter-mapping>
        <filter-name>springSecurityFilterChain</filter-name>
        <url-pattern>/*</url-pattern>
</filter-mapping>
```

## Spring Security ##
### Filter Overview ###

The following filters are registrated:

* /ws/resources/**
* /orders
* /products
* /supplies
* /search

### Authentication ###
#### Internal (database) ####

* Implements [AuthenticationProvider](http://docs.spring.io/autorepo/docs/spring-security/4.0.0.M1/apidocs/org/springframework/security/authentication/AuthenticationProvider.html)

#### Token authentication ####

* Responsible filter: [AbstractAuthenticationProcessingFilter](http://docs.spring.io/autorepo/docs/spring-security/3.2.1.RELEASE/apidocs/org/springframework/security/web/authentication/AbstractAuthenticationProcessingFilter.html)

#### Open ID ####

* Implements [AuthenticationUserDetailsService<T extends Authentication>](http://docs.spring.io/autorepo/docs/spring-security/3.2.4.RELEASE/apidocs/org/springframework/security/core/userdetails/AuthenticationUserDetailsService.html)

pom.xml
```
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-openid</artifactId>
	<version>3.2.5.RELEASE</version>
</dependency>
```

#### LDAP ####

* Use [ActiveDirectoryLdapAuthenticationProvider](http://docs.spring.io/autorepo/docs/spring-security/3.2.0.RELEASE/apidocs/org/springframework/security/ldap/authentication/ad/ActiveDirectoryLdapAuthenticationProvider.html)

pom.xml
```
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-ldap</artifactId>
	<version>3.2.5.RELEASE</version>
</dependency>
```