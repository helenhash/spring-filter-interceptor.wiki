## Intro

authentication and access control within the Spring ecosystem

Principal: Represents the currently authenticated user in a Spring Security context.

Security Context: Holds the authentication details

## Authentication

* In-memory authentication
* Database authentication
* JWT authentication: Uses JSON Web Tokens for stateless authentication in microservices or REST APIs.

### JWT Flow

#### JWT Structure

(stateless authentication)

> header.payload.signature

* Header: type of the token, the signing algorithm (HMAC SHA256 or RSA)

Then, Base64Url encoded

* Payload: claims - registered (ex: iss (issuer), exp (expiration time), sub (subject), aud (audience)), public, and private claims.

then Base64Url encoded

* Signature: encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that

Note: 
+ secret should be stored securely
+ You also should not store sensitive session data in browser storage due to lack of security.
+ But, If the JWT contains the necessary data, the need to query the database for certain operations may be reduced

More details

https://jwt.io/introduction

#### Flow example
![img_1.png](img_1.png)

> Generate JWT - User Authenticates: User logs in and gets a JWT from the server.

> Client Sends JWT: Client includes the JWT in the Authorization header for subsequent requests.

> Token Validation: On each request, Spring Security validates the JWT, extracts the user’s identity, and authorizes access.

Question: Should we store JWT in database ?

### Configuration

#### Setup in Spring Boot

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Note: Default - Protects all endpoints and requires authentication.

* Add the dependencies to your pom.xml
* Generate JWT Tokens: generate token, validate token - we can use available lib
* Create a filter to validate JWT tokens for incoming requests
  * Get token from request header (Authorization)
  * Extract to get username (or the other things)
  * validate token
* Update the Spring Security configuration to use the JWT filter using SecurityFilterChain
* Authentication Controller
* Implement UserDetailsService to load user details from your database or other data source

More details on source code

https://github.com/helenhash/spring-filter-interceptor

## Architecture (Deep)

Behind the scence

https://docs.spring.io/spring-security/reference/servlet/architecture.html

https://www.toptal.com/spring/spring-security-tutorial

https://200lab.io/blog/co-che-hoat-dong-cua-spring-security/?srsltid=AfmBOorVINyRCaOJdJP468JBgMLw4_ZnVpM8dNNWGz1mqCyB55xu8KIC

