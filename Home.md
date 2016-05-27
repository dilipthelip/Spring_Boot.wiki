Welcome to the Spring_Boot wiki!

## Step 1:
Create a QuickStart Maven application.

## Step 2:

Add the below Patent element in the pom.xml.

`<parent>`  
  `<groupId>org.springframework.boot</groupId>`  
  `<artifactId>spring-boot-starter-parent</artifactId>`  
  `<version>1.3.5.RELEASE</version>`  
`</parent>`  

### For Spring MVC:

Add the below dependency.

`<dependency>`  
	`<groupId>org.springframework.boot</groupId>`  
	`<artifactId>spring-boot-starter-web</artifactId>`  
`</dependency>`  


To enable Spring Boot:

**@SpringBootApplication** -> This annotation enables the spring boot.

`@SpringBootApplication`  
`public class App `  
`{`  
    `public static void main( String[] args )`  
    `{`  
        `System.out.println( "Hello World!" );`  
    `}`  
`}`  

