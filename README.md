# Campus Course & Records Manager (CCRM)

## 1. Project Overview

Campus Course & Records Manager (CCRM) is a console-based Java application for managing student and course records in an educational institution. Key features include:

- **Student Administration:** Create, update, list, and deactivate student profiles.
- **Course Management:** Add, update, and search for courses.
- **Enrollment & Grading:** Enroll/un-enroll students, record marks, and calculate grades.
- **Data Persistence:** Import/export data to CSV and create timestamped backups.

Built with Java SE, CCRM demonstrates OOP, NIO.2, Streams API, and design patterns.

---

## 2. How to Run the Application

### Prerequisites

- **Java Development Kit (JDK):** Version 11 or newer (tested with JDK 17).
- **IDE (Optional):** Visual Studio Code (Java Extension Pack) or Eclipse.

### Running from the Command Line

1. Open terminal and navigate to the project root (`CampusCourseRecordsManager`).
2. Compile the source code:

   ```bash
   javac -d bin src/App.java src/edu/ccrm/cli/*.java src/edu/ccrm/config/*.java src/edu/ccrm/domain/*.java src/edu/ccrm/exception/*.java src/edu/ccrm/io/*.java src/edu/ccrm/service/*.java src/edu/ccrm/util/*.java
   ```

3. Run the application:

   ```bash
   java -cp bin App
   ```

4. To enable assertions (validates business rules):

   ```bash
   java -ea -cp bin App
   ```

### Running from Visual Studio Code

1. Install [VS Code](https://code.visualstudio.com/) and the "Extension Pack for Java".
2. Open the project folder (`CampusCourseRecordsManager`).
3. Open `src/App.java` and click the "Run" button above the `main` method.

---

## 3. Java Platform Overview

### Evolution of Java

- **JDK 1.0 (1996):** Initial release.
- **J2SE 1.2 (1998):** Swing, Collections, strictfp.
- **J2SE 1.4 (2002):** assert, regex, exception chaining.
- **J2SE 5.0 (2004):** Generics, enums, annotations, autoboxing, for-each.
- **Java SE 7 (2011):** try-with-resources, Strings in switch, NIO.2.
- **Java SE 8 (2014):** Lambdas, Stream API, Date/Time API.
- **Java SE 11 (2018):** LTS release.
- **Java SE 17 (2021):** Latest LTS, sealed classes, pattern matching.

### Java Editions

| Feature      | Java ME (Micro Edition) | Java SE (Standard Edition) | Java EE (Enterprise Edition) |
|--------------|------------------------|----------------------------|------------------------------|
| Target       | Mobile/embedded        | Desktop/server             | Enterprise/distributed       |
| Core APIs    | Subset + device APIs   | Collections, I/O, etc.     | SE + web/persistence APIs    |
| Key Features | Small footprint        | JVM, JDBC, Swing, NIO      | Servlets, JSP, EJB, JPA      |

### Java Architecture

- **JVM:** Runs Java bytecode on any platform.
- **JRE:** JVM + class libraries for running Java apps.
- **JDK:** JRE + development tools (compiler, debugger, etc.).

---

## 4. Installation and Setup Guide

### A. JDK Installation (Windows)

1. Download JDK from [Oracle](https://www.oracle.com/java/technologies/downloads/) or [Adoptium](https://adoptium.net/).
2. Run the installer (`.msi`).
3. Set environment variables:
   - Create `JAVA_HOME` pointing to JDK directory.
   - Add `%JAVA_HOME%\bin` to `Path`.
4. Verify installation:

   ```bash
   java -version
   javac -version
   ```

### B. Project Setup in Visual Studio Code

1. Install VS Code and "Extension Pack for Java".
2. Open the project folder.
3. Open `src/App.java` and click "Run".

---

## 5. Syllabus Topic Mapping

| Syllabus Topic                | File(s) / Class / Method |
|-------------------------------|--------------------------|
| **Project Structure**         | Packages: `edu.ccrm.cli`, `config`, `domain`, `exception`, `io`, `service`, `util` |
| **OOP**                       | Encapsulation: private fields, public getters/setters (`Student.java`, `Course.java`) |
|                               | Inheritance: `Student`, `Instructor` extend abstract `Person` |
|                               | Abstraction: `Person.java` with abstract `getRole()` |
|                               | Polymorphism: `toString()` on `Student` in `CCRMApplication.listAllStudents()` |
| **Types & Classes**           | Immutable: `CourseCode.java` (final field, no setters) |
|                               | Static Nested: `Course.Builder` |
|                               | Enums: `Semester.java`, `Grade.java` |
| **Interfaces**                | `Persistable.java` contract |
| **Functional Programming**    | Lambdas/Streams: searching/filtering in services |
| **Advanced Concepts**         | Singleton: `AppConfig.java` |
|                               | Builder: `Course.java` |
| **Exception Handling**        | Custom: `DuplicateEnrollmentException.java`, `MaxCreditLimitExceededException.java` |
|                               | try-catch-finally: main loop in `CCRMApplication.java` |
|                               | Assertions: `Enrollment.setMarks()` |
| **Core APIs**                 | File I/O (NIO.2): `BackupService.java`, `ImportExportService.java` |
|                               | Files.walk: `BackupService.java` |
|                               | Date/Time: `LocalDate`, `LocalDateTime` |
|                               | Recursion: `RecursionUtils.calculateDirectorySize()` |
|                               | Language Constructs: switch, do-while, if-else in `CCRMApplication.java` |

---

## Folder Structure

- `src`: Source code
- `lib`: Dependencies
- `bin`: Compiled output
