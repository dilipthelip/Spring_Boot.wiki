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

**@SpringBootApplication** -> This annotation scans the project for spring components and autowires the most of the spring libraries by enabling auto configuration. 

**SpringApplication.run(App.class, args)** -> This line actually fires up the Spring Boot application as the main method here run as a pure Java application.

`@SpringBootApplication`  
`public class App `  
`{`  
    `public static void main( String[] args )`  
    `{`  
        ` SpringApplication.run(App.class, args);`  
    `}`  
`}`  

## Spring Boot Initializers:  
This is to generate a spring boot project based on your preference.

Go to the below link and then you can configure the starter based on the requirements.
http://start.spring.io/

The below link has some sample projects that are configured and ready to use.

https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples

### How does Spring Boot work ?  

![](https://drive.google.com/open?id=0B5VDgyDiegTaaWNTSmtMSl9hRU0)
