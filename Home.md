Welcome to the HelloSpringAnnotation wiki!

## Introduction

  This is a Spring Maven project with Java Configuration based on http://o7planning.org/en/10127/spring-tutorial-for-beginners. Spring 5.0.0 was used instead. @Bean, @Service, @Repository and @Component were used to annotate SpringBean. 

## Requirements

  * JDK 8
  * Maven 3.5.2
  * Eclipse Oxygen Release (4.7.0)
  * Spring 5.0.0.RELEASE
  * WildFly 10.0.0

## Steps

  * create a Maven project (not simple project)->catalog : internal, maven-archetype-quickstart 1.1->finish. 
    Remove App.java and AppTest.java
  * add maven-compiler-plugin to solve jdk version issue, 1.8
  * project->properties->Java Compiler 
                                     ->JDK Compliance uncheck Use complaince from execution env on Java Build Path, 
                                        choose Use default.
                                     ->Java Class Path, remove jdk1.5, use workspace default 1.8
  * add spring-core and spring-context dependencies, Spring Framework 5.0.0.RELEASE
  
