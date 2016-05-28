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

![](https://photos.google.com/photo/AF1QipPqphSqzAD_V5bzJ9W17rhFj6wO-Mh7Q6IPevQy)

**1)** Public static void main()   
Starts Java and then the application.  

**2)**@SpringBootApplication Annotation:  
A convenience annotation that wraps commonly used annotations with Spring boot. 

**3)**SpringBootApplication annotation has the following annotation behind the scenes.
@Configuration - it acts as a Spring XML configuration. Instead of using Xmls to define the configuration here we are using Java to define the configurations.  
@EnableAutoConfiguration - This is a Spring boot specific annotation.Based on the type of project it autowires all the dependencies. If it is a web(spring mvc - spring-boot-starter-web)  then it autowires all the web related spring libraries.  
@ComponentScan - It scans for the classes that are annotated with @controllers, @Services etc,.  

**4)**SpringApplication.run: Starts Spring, Creates spring context,applies annotation and sets up container.  

**### Why Move to Containerless Deployments?**  

