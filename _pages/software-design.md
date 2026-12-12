---
title: "Software Design and Engineering"
layout: single
permalink: /software-design/
toc: true
toc_sticky: true
toc_label: "Contents"
---


## Original Artifact
[View the relevant original artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/original)

## Enhanced Artifact
[View my enhanced artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/enhanced)

## Narrative
<!--FINISH this section-->
[View the full narrative here](https://github.com/AnyaMikesell/CS499/blob/cs330-3d-graphics-scene/narratives/Software_Design_Engineering_Narrative_AMikesell.pdf)

### Artifact Description
The original artifact utilized for this enhancement was the SceneManager.cpp file created within the CS-330: Computational Graphics and Visualization course. This file was originally completed in December 2025, with the purpose of preparing and rendering a static 3D recreation of a real-life 2D scene image using OpenGL. This single file included all of the necessary functionalities for creating OpenGL textures and materials, configuring lighting, and building and rendering scene objects. The original artifact also contained several hardcoded transformation values and resource definitions, redundant workflows, and repetitive processes, while lacking proper explanations for design decisions. In addition, this artifact contained several bugs, including the use of incorrect OpenGL functions, improper memory deallocation, redundant variable assignments, missing validation for return values and inputs, and missing handlers for invalid or unexpected conditions.

### Artifact Justification
This artifact was initially chosen due to its alignment with my career aspirations. I am interested in graphics development and technical art, and as such, this computational graphics and visualization project was a strong choice. However, it is uncommon in modern graphics development pipelines to rely on the low-level manual object creation and placement present within the original artifact, thus, I chose to enhance the artifact by migrating it to a modern graphics engine with a modern workflow. As mentioned above, the original artifact contained several weaknesses related to software engineering and design, particularly in terms of architecture and alignment with software design principles and industry standards. Thus, there were ample opportunities to improve this artifact and demonstrate my skills and abilities in software development. 

### Artifact Improvements
* **Improved Software Architecture:** I migrated the original monolithic OpenGL implementation to a modular, component-based Unity architecture. In doing so, I separated the application's responsibilities into dedicated classes and components, implemented an organized project hierarchy, and utilized root GameObjects to group related scene objects.
* **Generic Asset Management:** In completing this architectural restructuring, I implemented a generic AssetManager class to load, manage, and provide shared access to materials and custom shape meshes. This replaced the original hardcoded resource definitions with dynamically loaded assets stored in dictionaries, reducing redundant asset instantiation while improving resource management.
* **Reusable Factory and Utility Classes:** I implemented dedicated factory and helper classes, including MeshBuilder, LightingManager, BuildingHelper, and TransformHelper, to centralize repetitive operations and improve reusability and scalability.
* **Dynamic Positioning and Procedural Generation:** I replaced the original hardcoded transformation values with named constants and mathematically derived relative position values. In addition, I implemented procedural generation for the lava lamp wax spheres, incorporating randomized sizes and positions with conditional constraints to prevent excessive sphere sizes, positions exceeding the lava lamp boundaries, and excessive sphere overlap.
* **Improved Error Handling and Defensive Programming:** I utilized null validation, bounds checks, generation limits, loop iteration limits, exception-safe library functions, and mathematical clamping to prevent invalid operations and improve application stability. Additionally, I incorporated privacy, encapsulation, and resource integrity considerations through limited variable scopes, shared object instances, and private, static, and read-only fields to prevent unintentional data modifications and ensure global resource integrity and consistency.
* **Adopted Modern Unity Development Practices:** I replaced several manually implemented OpenGL workflows with Unity editor functionalities, including asset and mesh creations, while adhering to Unity's recommended development practices, Microsoft's C# development guidelines, and industry standards and best practices for C# development within Unity.

**Improved Artifact Architecture**

```
.
└── Assets/
    ├── CS330_MigratedScene/
    │   └── Code/
    │       ├── Core/
    │       │   ├── Configurations/
    │       │   │   └── LightingConfiguration.cs
    │       │   ├── Helpers/
    │       │   │   ├── CollisionHelper.cs
    │       │   │   ├── MeshHelper.cs
    │       │   │   ├── TaperedCylinderHelper.cs
    │       │   │   └── TransformHelper.cs
    │       │   ├── LavaLampData.cs
    │       │   ├── SceneBootstrapper.cs
    │       │   └── SceneBuilder.cs
    │       ├── Generation/
    │       │   ├── Builders/
    │       │   │   ├── CandleBuilder.cs
    │       │   │   ├── GoldenSnitchBuilder.cs
    │       │   │   ├── LavaLampBuilder.cs
    │       │   │   ├── LightSwitchBuilder.cs
    │       │   │   ├── MusicBoxBuilder.cs
    │       │   │   ├── PaintingBuilder.cs
    │       │   │   ├── SwordBuilder.cs
    │       │   │   ├── SwordStandBuilder.cs
    │       │   │   ├── TableBuilder.cs
    │       │   │   ├── TreeBuilder.cs
    │       │   │   └── WallBuilder.cs
    │       │   └── WaxSphereGenerator.cs
    │       ├── Graphics/
    │       │   ├── AssetManager.cs
    │       │   ├── LightingManager.cs
    │       │   └── MeshBuilder.cs
    │       ├── Interactions/
    │       │   ├── CameraController.cs
    │       │   ├── RestartSimulation.cs
    │       │   └── ToggleMerging.cs
    │       └── Simulations/
    │           ├── WaxSphere.cs
    │           └── WaxSphereSimulation.cs
    ├── Resources/
    │   ├── Decals/
    │   │   ├── HPAlways.png
    │   │   └── HPCrest.png
    │   ├── Materials/
    │   │   ├── M_BlackCeramic.mat
    │   │   ├── M_GalaxyMetal.mat
    │   │   ├── M_GlossyWood.mat
    │   │   ├── M_Gold.mat
    │   │   ├── M_GrayPlastic.mat
    │   │   ├── M_HPAlways.mat
    │   │   ├── M_HPCrest.mat
    │   │   ├── M_LavaLampGlass.mat
    │   │   ├── M_Leather.mat
    │   │   ├── M_MatteWood.mat
    │   │   ├── M_PaintedWood.mat
    │   │   ├── M_Painting.mat
    │   │   ├── M_Paper.mat
    │   │   ├── M_Plastic.mat
    │   │   ├── M_Silver.mat
    │   │   ├── M_Stucco.mat
    │   │   ├── M_SwordHandle.mat
    │   │   ├── M_TransparentPlastic.mat
    │   │   ├── M_Tree.mat
    │   │   └── M_Wax.mat
    │   ├── Meshes/
    │   │   ├── Cone.asset
    │   │   ├── HalfSphere.asset
    │   │   ├── HalfTorus.asset
    │   │   ├── Prism.asset
    │   │   ├── TaperedCylinder.asset
    │   │   └── TriangularPyramid.asset
    │   └── Textures/
    │       ├── blackWood 1.png
    │       ├── blackWood.png
    │       ├── blueNebula08.png
    │       ├── darkLeather 1.png
    │       ├── darkLeather.png
    │       ├── galaxyPainting.png
    │       ├── ice.png
    │       ├── pineWood.png
    │       ├── shinyGold 1.png
    │       ├── shinyGold.png
    │       ├── sparkleRed 1.png
    │       ├── sparkleRed.png
    │       ├── stuccoWallPaint 1.jpg
    │       ├── stuccoWallPaint.jpg
    │       ├── swordHandle 1.png
    │       ├── swordHandle.png
    │       └── woodTable001.jpg
    └── Tests/
        └── SimulationPerformanceTests.cs
```

*Note: Auto-generated directories and third-party packages are omitted for clarity.\n
       Texture files with appended '1' are normal maps created from the base texture images.*

### Demonstrated Skills
* **Software Architecture and Object-Oriented Design:** These improvements demonstrate my ability to refactor monolithic applications into modular, maintainable architectures using encapsulation, abstraction, separation of concerns (SOC), and the single responsibility principle (SRP).
* **Generic Programming and Code Reusability:** These improvements demonstrate my ability to implement generic classes and methods, reusable factory patterns, and shared helper classes to reduce code duplication and improve scalability.
* **Data Structures and Resource Management:** These improvements demonstrate my understanding of memory management, shared object instances, dictionaries, and resource loading strategies in the minimization of unnecessary allocations and efficiency improvement.
* **Mathematical and Procedural Programming:** These improvements demonstrate my ability to implement mathematical transformations, relative positioning, procedural generation, and rule-based constraints to produce dynamically configured graphics scenes.
* **Defensive Programming and Error Handling:** These improvements demonstrate my ability to anticipate invalid conditions and implement proactive validation, bounds checking, resource integrity safeguards, and platform-appropriate error handling.
* **Technical Adaptability and Software Migration:** These improvements demonstrate my ability to transfer an existing application between programming languages, development environments, and graphics technologies while adapting to modern architectural patterns and industry standards.

### Course Outcome Achievement
The goal for this enhancement was to achieve course outcomes 2, 3, and 4, involving professional technical communication, designing computational solutions using algorithmic principles, and utilizing innovative techniques, skills, and tools in computing solutions. Through the use of embedded C# documentation comments in XML, my completed code review, and my thorough file header comments, course outcome 2 has been achieved. Through the use of mathematical, rule-based, and algorithmic procedural generation techniques, as well as my consideration of memory and graphics trade-offs, course outcomes 3 and 4 have also been achieved. Course outcome 4, however, is also demonstrated through the overall migration process as I recreated this program within a modern graphics engine while following current Unity recommendations and guidelines. While the expected course outcomes have been achieved, this enhancement also demonstrated some competency with course outcome number 5 as I maintained a security mindset and implemented several defensive programming techniques. For example, my implementations intentionally consider privacy, encapsulation, and resource integrity through the use of limited variable scopes, shared object instances, and modular design, as well as private, static, and read only class members and data structures.

### Enhancement Reflection
#### What I learned
* **Unity and C# Development:** Through this enhancement, I gained experience with Unity development, including its component-based and data-driven architectures, scripting API, asset management capabilities, and recommended development workflows.
* **Modern Graphics Development Pipelines:** I learned how modern graphics engines simplify traditional graphics programming through editor-based asset creation, reusable components, and hierarchical scene organization.
* **Generic Programming and Abstraction:** This experience improved my understanding of generic classes, methods, and reusable software architectures through the implementation of the generic AssetManager class and reusable utility classes.
* **Coordinate Systems and Transformations:** I learned how Unity's coordinate system differs from that of OpenGL as Unity utilizes a left-handed coordinate system, as opposed to the right-handed system utilized by OpenGL. Additionally, I learned that Unity's world scale is interpreted in terms of meters, which directly impacts object scaling and transformations. I also learned that several Unity primitives lack customizable scaling options, necessitating uniform scaling for such objects. 
* **Memory Management and Resource Optimization:** This experience improved my understanding of asset instantiation, shared resource references, memory allocation, and the value of avoiding unnecessary runtime object instantiations.
* **Architectural Planning and Design Principles:** From this experience, I gained a stronger appreciation for designing detailed architectures that support separation of concerns (SOC), modularity, and designing reusable systems that are easily scalable and maintainable. 

#### Enhancement Challenges
* **Adapting to an Unfamiliar Development Environment:**
* **Graphics Rendering and Z-Fighting:**
* **Procedural Generation Constraints:**
* **Custom Mesh Development:**
* **Architectural Planning and Implementation:**
* **Balancing Project Scope and Time Constraints:**

## Future Improvements
* **Improved Custom Mesh Implementation:**
* **Proper Decal Rendering:**
* **Enhanced Procedural Generation:**
* **Prefab Utilization:**
* **More Comprehensive Architectural Planning:**

## Playable Demo Build
Demo the enhanced Unity scene and lava lamp simulation directly from your browser:

<!-- Open demo build in new tab/window -->
[Launch Simulation](/demo/){: .btn .btn--primary target="_blank"}

This build allows users to interact with the enhanced Unity scene and lava lamp simulation.

### Demo Controls
**For basic camera movement, the right mouse button must be clicked and held down.**

| Action | Input |
| :--- | :--- |
| Quit / Exit / End Demo | Press 'Esc' |
| Toggle Sphere Merging | On-Screen Button |
| Restart Simulation | On-Screen Button |
| Switch to Perspective View | Press 'p' |
| Switch to Orthographic View | Press 'o' |
| Orbit Camera | Right Mouse Button + Drag |
| Pan Left | Right Mouse Button + Press 'a' |
| Pan Right | Right Mouse Button + Press 'd' |
| Pan Up | Right Mouse Button + Press 'q' |
| Pan Down | Right Mouse Button + Press 'e' |
| Zoom In | Right Mouse Button + Press 'w' |
| Zoom Out | Right Mouse Button + Press 's' |

### Features Demonstrated
* Procedural generation
* Custom 3D lava lamp simulation
* Physics-based wax sphere simulation
* Collision detection and resolution
* Sphere merging and separation behavior
* Interactive camera controlls
* User-controlled merge behavior

*<b>Orthographic View Mode</b>*
![Centered image](/assets/images/orthographic_view.png){: .align-center}

*<b>Perspective View Mode</b>*
![Centered image](/assets/images/perspective_view.png){: .align-center}
