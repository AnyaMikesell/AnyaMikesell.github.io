---
title: "Databases"
layout: single
permalink: /databases/
toc: true
toc_sticky: true
toc_label: "Contents"
---

<b>Original Artifact</b>
<br>[View the original artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs360-inventory-app/original)

<b>Enhanced Artifact</b>
<br>[View the enhanced artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/room-migration)

<b>Enhancement Narrative</b>
<br>[View the full enhancement narrative on GitHub](https://github.com/AnyaMikesell/CS499/blob/room-migration/enhancements/Databases_Narrative_AMikesell.pdf)

## Narrative and Enhancement Overview
### Artifact Description
The original artifact chosen for this enhancement was my InventoryDatabase.java file that I created as part of the CS-360: Mobile Architecture and Programing course. This file was originally completed in April 2026 as a centralized warehouse inventory management database. While this database was functional, this single file contained seven separate database tables and classes, one hundred twenty-two methods, and was accessed by a total of twelve activities, manager classes, and adapters. This file also contained several methods that implemented business logic and which, therefore, should not have been contained within the database class. This combination of functionalities and concerns reduced the maintainability, scalability, and modularity of the database and the overall application architecture due to the tight coupling between the different application layers. 

### Artifact Justification
This artifact, while not directly aligned with my career aspirations, provided ample opportunities for me to demonstrate my skills and abilities in software development. The skills and knowledge demonstrated through this enhancement, despite the lack of graphics development, remain highly applicable to my career aspirations in computational graphics and visualization. This enhancement involved migrating the original SQLiteOpenHelper database class to the Android Room persistence library, which required architectural modifications, improved modularity, and broader refactoring of the entire application. Through this enhancement, I demonstrated my ability to perform data-oriented migrations while ensuring data persistence, integrity, security, and privacy. These skills are applicable to pipeline migration, general software development, and data-oriented architectural implementations. 

The purpose of this migration was to semi-modernize the original tightly coupled, raw SQLite database implementation through Android’s Room persistence library, providing an abstraction layer over the SQLite database. In doing so, I followed modern Android development guidelines, implementing a scalable MVVM (Model-View-ViewModel) architecture. This migration reduced the presence of raw SQL queries, de-coupled UI activities from the database, and improved database abstraction, separation of concerns, and application security. 

### Artifact Improvements
* **Migrated Original SQLiteOpenHelper Database to Android Room:** The original monolithic SQLiteOpenHelper class was migrated to Android's Room Persistence Library. This migration involved significant architectural redesigns due to Room's expectation of a separated, component-based architecture. As such, the enhanced artifact offers significantly improved modularity and separation of concerns (SoC), as well as improved maintainability and scalability.
* **Implemented Modern Architectural Design Patterns:** This migration necessitated the creation of Room Entities, DAOs, a Migration path, and a new Room database class. In addition to these implementations, however, in following modern Android development guidelines and best practices, I also implemented an MVVM (Model-View-ViewModel) architecture and repository design pattern. As such, the enhanced database implementation is abstracted through multiple application layers and decoupled from the UI and activity logic. Specifically, rather than directly querying the database, the activities now interact with the ViewModels, which provide abstractions to the business logic within the repository implementations. These repositories then interact with the DAO interfaces to query the database. This architecture is further improved through the use of models, which represent complex aggregated queries, reducing the total number of queries executed and improving the relational data modeling. Thus, this enhanced artifact offers improved modularity, separation of concerns (SoC), testability, scalability, and maintainability.
* **Improved Business Logic Through Database Table Redesign:** The original implementation combined the concept of products and shipment batches into a single table, preventing distinct products from having more than one expiration date. To address this issue, I split the original products table into two distinct tables: products and product_batches. 
* **Improved Data Persistence:** The original artifact's onUpgrade() method deleted the database tables and recreated them during each database version upgrade. As a result, this implementation lacked data persistence as any existing data was deleted during these upgrades. This enhancement, however, addresses this concern through the migration path which carefully copies data from the original tables to new, temporary tables, before deleting the old tables and renaming the new ones to maintain the original names. This migration path also includes safeguards for data which may have been previously non-existent by setting the data for such rows to null or zero. This ensures that all existing data is persisted through the migration despite missing or potentially invalid data, thereby improving the database's stability, reliability, and resilience. 
* **Singleton Database Instance:** Following Android development guidelines and best practices, I implemented a custom Application class responsible for creating, managing, and sharing a singleton Room database instance. In addition to this, however, this class also creates and manages shared instances for the repositories and an asynchronous background thread on which the database queries are executed. Through dependency injection, this class provides the repositories with the shared database instance as well as any required repository instances, and a shared, asynchronous ExecutorService instance. As such, the enhanced artifact offers improved single-responsibility and separation of concern adherence, as well as improved global state synchronization.
* **Reduced Feature Bloat:** The original enhancement included three tables which were added on as additional features, rather than required functionalities. The related activity logic, however, was never originally completed for any of these methods, nor were the database queries. As such, to maintain a reasonable enhancement scope without migrating this feature bloat to the enhanced artifact, these tables were removed during the migration process. However, in the instance that I may want to revisit these features at a later date, the layout and activity files were saved, though these are not actively being utilized. 
* **Implemented Thread-Safe Database Query Methods:** Through the use of a shared, asynchronous ExecutorService background thread, observer-based LiveData updates, and Future objects, thread-safety considerations were maintained. This asynchronous background thread is required to prevent database queries from blocking the UI thread. In addition, the use of LiveData significantly reduces activity complexity while improving the UX by enabling automatic data updates. While not asynchronous, Future objects were utilized to return custom AuthResponse and DatabaseResponse messages communicating the outcome of sensitive, security-related database queries.
* **Improved Authentication and Authorization Mechanisms:** The original artifact implemented password hashing via BCrypt, as well as Role-Based-Access-Control (RBAC), invalid login handling, and status-based authentication measures. This enhancement significantly improved upon these implementations through the integration of maximum login attempt caps, progressive account lockouts upon repeated authentication failures, improved session persistence via SharedPreferences, and a custom AuthResult class that enables the validation of authentication-specific database queries.
* **Removed Hardcoded Credentials and Environment Variables:**
* **Improved Session Persistence and Management:**
* **Comprehensive Automated Testing:**
* **Completed Features Which Were Initially Incomplete:**
* **Detailed Documentation of Migration:**

**Improved Artifact Architecture**

```

```

*Note: Auto-generated directories and third-party packages are omitted for clarity.*

### Demonstrated Skills
* **:** 

### Course Outcome Achievement
As anticipated, all five course outcomes have been achieved through the completion of this enhancement. Course outcome number one involves developing collaborative environments that support organizational decision making for diverse audiences. This outcome has been achieved through the persistence of role-specific warehouse management functionalities as well as the thorough documentation completed throughout this enhancement. For example, users with administrative roles maintain the ability to view audit logs, manage user accounts, create new employee accounts, and manage inventory items. Similarly, specialists and managers are able to create, update, and delete inventory items, while associates are only able to view the inventory items and make minor updates to item details. Thus, the application and database queries support the needs and workflows of the identified employee roles. The pre-migration and post-migration entity-relationship and architectural diagrams provide visual documentation of the original and enhanced database implementations. These diagrams illustrate the inter-dependencies and flaws present within the original implementation along with the optimizations and abstractions created through the completed enhancement. Together, these diagrams support my software development and architectural design decisions, creating a collaborative environment in which stakeholders can better understand and follow the enhancement process, design decisions, and artifact improvements implemented. 

Course outcome number two involves developing and delivering professional visual, oral, and written communications. In previous milestones, this outcome was achieved through the oral code review video and enhancement overviews, thorough C# documentation comments, header file comments, enhancement narratives, and a playable build. The development of pre-migration and post-migration entity-relationship and architectural diagrams, HTML testing reports, consistent file header comments, and the completion of this enhancement narrative further demonstrate the achievement of this outcome. 

Course outcome number three involves using algorithms in the development of computing solutions while evaluating design trade-offs. This outcome was achieved through algorithmic SQL queries such as relational joins combined with aggregation, filtering, and grouping algorithms, as well as observer-based automatic LiveData update methods. These SQL queries moved the computational logic out of the UI activities and into the database engine, removing the necessity for manually iterating over collections or lists. I considered several enhancement design alternatives, including activity-based processing with simple SQL queries, cascading deletions for all tables, and direct activity-repository communications. These alternatives, however, would have resulted in reduced data integrity, efficiency, and maintainability. As such, the higher architectural complexity of the final implementations are acceptable trade-offs. 

Course outcome number four involves the use of well-founded and innovative skills, techniques, or tools in the development of computing solutions. This outcome was achieved through the migration to Android’s Room persistence library using the MVVM and repository patterns. This process incorporated several industry-standard implementations including DOAs, entities, repositories, ViewModels, LiveData components, foreign key constraints, and automated database and application testing. These technologies improved the application’s maintainability, data integrity, scalability, and testability, while delivering meaningful business value through reliable inventory management, audit logging, and automated data validation functionalities. In addition, due to these considerations and the support of Android development guidelines, the enhanced artifact more closely reflects modern professional software development practices and expectations. 

The final course outcome involves maintaining a security mindset that anticipates and protects the application against potential adversarial exploits. This outcome was achieved through the implementation of defense in depth practices. This includes the use of parameterized SQL queries, password complexity requirements, progressive account lockout mechanisms, role-based access control (RBAC), and BCrypt-based password hashing. In addition, I implemented an initial administrator account creation activity that executes only upon the application’s first launch, eliminating the necessity for externally injected credentials or environment variables. Additional security improvements include more comprehensive input validation constraints, null validation checks, boundary checks, conditional validations, exception handling, and logging throughout the application. Furthermore, I improved the SessionManager class through the integration of optional SharedPreferences to provide more persistent session management. My use of thread-safe database queries using ExecutorService and observer-based LiveData updates, as well as centralized InputValidator, DatabaseResult, and AuthResult classes further improve the application’s reliability and stability. Finally, I implemented automated testing classes specifically targeting authentication, authorization, and input validation, with thorough edge-case considerations. These implementations provide layered protections against SQL injections, brute force attacks, unauthorized access, permission escalations, data integrity violations, race conditions, data privacy concerns, credential exposure, and unexpected application crashes. 

### Enhancement Reflection
#### What I learned
* **:** 

#### Enhancement Challenges
* **:**  

## Future Improvements
* **:** 

