Spring Dependency Injection using Java-Based Configuration
=============================================================

This project demonstrates how to use Spring's Dependency Injection (DI)
without XML configuration, using Java-based configuration with annotations.

Files included:
 - Course.java      : Dependency class
 - Student.java     : Dependent class
 - AppConfig.java   : @Configuration class defining @Bean methods
 - MainApp.java     : Main class to test DI

Steps to run:
 1. Ensure Spring Core and Context JARs are in the classpath.
 2. Compile all Java files.
 3. Run MainApp.java.
 4. Observe output showing injected Course into Student.

Expected Output:
-----------------
Student Name: Alice
Enrolled Course: Spring Framework

Required Dependencies (Maven/Manual JARs):
------------------------------------------
 - spring-core
 - spring-context
 - spring-beans

Note: All files are placed in a single folder as requested.
