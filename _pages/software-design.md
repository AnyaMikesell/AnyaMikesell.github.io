---
title: "Software Design and Engineering"
layout: single
permalink: /software-design/
toc: true
toc_sticky: true
toc_label: "Contents"
gallery:
  - url: /assets/images/orthographic_view.png
    image_path: /assets/images/orthographic_view.png
    alt: "Orthographic Camera View"
    title: "Orthographic Camera View"
  - url: /assets/images/perspective_view.png
    image_path: /assets/images/perspective_view.png
    alt: "Perspective Camera View"
    title: "Perspective Camera View"
  - url: /assets/images/left_side_view.png
    image_path: /assets/images/left_side_view.png
    alt: "Left Side Scene View"
    title: "Left Side Scene View"
  - url: /assets/images/right_side_view.png
    image_path: /assets/images/right_sided_view.png
    alt: "Right Side Scene View"
    title: "Right Side Scene View"
---

## Scene Views
<!-- 2x2 Grid of scene screenshot images -->
<b>Final Unity Scene</b>
<br>*Orthographic, perspective, left, and right scene views*

{% include gallery layout="half" %}

<b>Original Artifact</b>
<br>[View the original artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/original)

<b>Enhanced Artifact</b>
<br>[View the enhanced artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/enhanced)

<b>Enhancement Narrative</b>
<br>[View the full enhancement narrative on GitHub](https://github.com/AnyaMikesell/CS499/blob/cs330-3d-graphics-scene/narratives/Software_Design_Engineering_Narrative_AMikesell.pdf)

## Narrative and Enhancement Overview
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

*Note: Auto-generated directories and third-party packages are omitted for clarity.<br>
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
* **Modern Graphics Development Pipelines:** I learned how modern graphics engines simplify traditional graphics programming through editor-based asset creation, reusable prefabs and components, and hierarchical scene organization.
* **Generic Programming and Abstraction:** This experience improved my understanding of generic classes, methods, and reusable software architectures through the implementation of the generic AssetManager class and reusable utility classes.
* **Coordinate Systems and Transformations:** I learned how Unity's coordinate system differs from that of OpenGL as Unity utilizes a left-handed coordinate system, as opposed to the right-handed system utilized by OpenGL. Additionally, I learned that Unity's world scale is interpreted in terms of meters, which directly impacts object scaling and transformations. In addition, while it is common for OpenGL created meshes to utilize initial world scales of (1, 1, 1), some Unity primitives deviate from this concept. I also learned that several Unity primitives lack non-uniform scaling functionalities, preventing desirable scaling. 
* **Memory Management and Resource Optimization:** This experience improved my understanding of asset instantiation, shared resource references, memory allocation, and the value of avoiding unnecessary runtime object instantiations.
* **Architectural Planning and Design Principles:** From this experience, I gained a stronger appreciation for designing detailed architectures that support separation of concerns (SOC), modularity, and designing reusable systems that are easily scalable and maintainable. In addition, the limited time constraints and complexity of this migration highlighted the importance of following the YAGNI (You Aren't Gonna Need It), KISS (Keep it Simple, Stupid), and DRY (Don't Repeat Yourself) principles.

#### Enhancement Challenges
* **Adapting to an Unfamiliar Development Environment:** Due to my lack of previous experience with Unity and C#, I had to conduct extensive research throughout the enhancement process and perform repeated code refactoring as I discovered more appropriate library functions and modern implementation techniques.
* **Graphics Rendering and Z-Fighting:** Throughout this process, I encountered challenges with decal rendering using Unity's DecalProjector component, resulting in significant rendering errors. Due to time constraints, I resolved these issues by implementing a similar method to the one utilized in the original OpenGL artifact, in which positional offsets were added to prevent Z-fighting. 
* **Procedural Generation Constraints:** In implementing the procedural generation of the lava lamp wax spheres, the initial logic produced unrealistic results, including clustered positioning, insufficient variations in size, and spheres protruding past the lamp's glass. Resolving these issues required iterative refinements of the generation constraints and positioning calculations.
* **Custom Mesh Development:** Since Unity does not provide readily available half torus, tapered cylinder, half sphere, cone, prism, or triangular pyramid shape meshes, I attempted to create my own using Unity's ProBuilder tool within the Unity editor. While the tapered  cylinder, half sphere, cone, and prism meshes were satisfactory, I encountered significant scaling and rendering issues with the half torus and triangular pyramid meshes. Due to this and the project time constraints, I was unable to recreate the candy cane object present within the original scene, despite attempting several alternative approaches.
* **Architectural Planning and Implementation:** My initial architectural plan lacked several necessary functionalities and did not adequately separate certain responsibilities. Due to this, I had to introduce additional classes and refactor existing implementations throughout the migration process.
* **Balancing Project Scope and Time Constraints:** The challenges associated with the custom mesh development and graphics rendering required adjustments to the original enhancement scope. Due to the limited development time provided and the significance of these challenges, I chose to prioritize architectural improvements, procedural generation, and the preservation of the original artifact's functionalities over spending excessive time on individual graphical elements. 

## Future Improvements
* **Improved Custom Mesh Implementation:** As a future improvement to this artifact, I may revisit the candy cane mesh implementation to support non-uniform scaling without visual distortions. In doing so, I could explore alternative mesh construction techniques for reusable prefabricated components.
* **Proper Decal Rendering:** The position-offset approach utilized for the music box decals could be revisited to utilize more appropriate rendering techniques. Specifically, I could explore proper utilization of Unity's DecalProjector component to improve visual accuracy and eliminate reliance on arbitrary positional offsets.
* **Enhanced Procedural Generation:** The procedural generation algorithms could be refined to improve variations in object sizes, positions, and shapes, while maintaining realistic constraints and preventing invalid behavior. 
* **Prefab Utilization:** Reusable prefabs could be implemented for complex scene objects to simplify object creation, improve consistency, and reduce scaling complexities.


## Playable Demo Build
Demo the enhanced Unity scene and lava lamp simulation directly from your browser:

<!-- Open demo build in new tab/window -->
*Please note that this demo is intended for use on computers and is not fully compatible with mobile devices*

[Launch Simulation](/demo/){: .btn .btn--primary target="_blank"}

This build allows users to interact with the enhanced Unity scene and lava lamp simulation.

### Demo Controls
**For basic camera movement, the right mouse button must be clicked and held down.**

*Note: These controls require the connection of a keyboard and mouse*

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
* User-controlled simulation reset behavior
