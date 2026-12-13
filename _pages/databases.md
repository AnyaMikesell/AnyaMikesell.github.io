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
* **:**

**Improved Artifact Architecture**

```

```

*Note: Auto-generated directories and third-party packages are omitted for clarity.*

### Demonstrated Skills
* **:** 

### Course Outcome Achievement


### Enhancement Reflection
#### What I learned
* **:** 

#### Enhancement Challenges
* **:**  

## Future Improvements
* **:** 

