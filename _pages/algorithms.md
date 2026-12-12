---
title: "Algorithms and Data Structures"
layout: single
permalink: /algorithms/
toc: true
toc_sticky: true
toc_label: "Contents"
---

## Original Artifact
[View the relevant original artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/original)

## Enhanced Artifact
[View my enhanced artifact files on GitHub](https://github.com/AnyaMikesell/CS499/tree/cs330-3d-graphics-scene/enhanced)

## Narrative and Enhancement Overview
[View the full narrative here](https://github.com/AnyaMikesell/CS499/blob/cs330-3d-graphics-scene/narratives/Algorithms_Data_Structures_Narrative_AMikesell.pdf)
### Artifact Description
The original artifact chosen for this enhancement is the SceneManager.cpp file created within the CS-330: Computational Graphics and Visualization course. This is the same artifact that was utilized for the software design and engineering enhancement. This artifact was originally created in December 2025 as part of a course project in which a real-life static scene was recreated using OpenGL 3D graphics development. This specific file contained the functionality necessary to prepare and render the scene, including loading and creating textures and materials, configuring lighting, and rendering scene objects. For the first enhancement, this scene was migrated to Unity using C# scripts. The second enhancement improved upon this Unity implementation through the addition of dynamic simulation behavior and additional user interaction capabilities.

### Artifact Justification
The selection of this artifact was made based on its relevance to my career aspirations involving technical art and graphics development. This artifact was previously migrated to a modern graphics engine during the first enhancement, which improved the program’s stability, modularity, scalability, and memory overhead. While this initial enhancement utilized procedural generation for the creation and placement of the wax spheres, the scene remained entirely static. 

Therefore, to demonstrate my skills in algorithms and data structures, my plan for this second enhancement was to transform this artifact into a dynamic scene through the implementation of a custom 3D real-time lava lamp wax sphere simulation algorithm. Specifically, this plan involved the implementation of a custom brute-force collision-detection and resolution algorithm enabling dynamic wax sphere movement and interaction. The goal for this enhancement was to demonstrate my ability to design and implement physics-based simulation systems using custom algorithmic solutions. 

#### Original Collision Detection Algorithm Proposal

```
HandleCollisions() {
	UpdateSpherePositions()
	FOR EACH sphere
		CheckWallCollision()
		IF collision
			AdjustPosition()
		END IF
		FOR EACH subsequent sphere
			CheckSphereCollision()
			IF collision
				CalcOverlap()
				IF overlap >= mergeThreshold
					mergeSpheres()
				ELSE
					separateSpheres()
				END IF
			END IF
		END FOR
	END FOR
}
```

#### Final Collision Detection Algorithm

```
private void HandleCollisions()
{
    for (int i = 0; i < m_waxSpheres.Count; i++)
    {
        // Check for sphere-wall collisions
        if (CollisionHelper.CheckSphereWallCollision(m_waxSpheres[i], m_lavaLampData))
        {
            // Adjust sphere positions to gently slide against wall to resolve collision
            AdjustSpherePosition(i);
        }

        for (int j = i + 1; j < m_waxSpheres.Count; j++)
        {
            // Check for sphere-sphere collisions
            if (!CollisionHelper.CheckSphereSphereCollision(
                m_waxSpheres[i].Position,
                m_waxSpheres[i].Radius,
                m_waxSpheres[j].Position,
                m_waxSpheres[j].Radius))
            {
                continue;
            }
           
            float overlap = CollisionHelper.CalculateSphereOverlap(
                m_waxSpheres[i].Position, 
                m_waxSpheres[i].Radius, 
                m_waxSpheres[j].Position, 
                m_waxSpheres[j].Radius);
            
            // Allows spheres to overlap up to 1/4 the smaller sphere's radius; improves realism
            float minRadius = Mathf.Min(m_waxSpheres[i].Radius, m_waxSpheres[j].Radius);
            float allowedOverlap = 0.25f * minRadius;

            // Don't do anything if sphere-sphere overlap does NOT exceed allowed overlap
            if (overlap <= allowedOverlap)
            {
                continue;
            }

            // For separation behavior; MergeSpheres calls SeparateSpheres if merging will cause collision
            float excessOverlap = overlap - allowedOverlap;

            // Prevent merging behavior at the very beginning of simulation
            if (m_elapsedMergeTime < m_mergeUnlockTime)
            {
                m_elapsedMergeTime += Time.fixedDeltaTime;
                continue;
            }

            if (CanSpheresMerge(m_waxSpheres[i], m_waxSpheres[j], overlap, minRadius))
            {
                if (MergeSpheres(i, j, excessOverlap, m_separationFactor))
                {
                    m_timeSinceLastMerge = 0f;
                    return;
                }
            }

            // If spheres are slow enough to merge but not overlapping enough to merge
            else if (IsVelocityLow(m_waxSpheres[i], m_waxSpheres[j]))
            {
                continue;
            }

            // If velocity is too high, gently separate the spheres
            // so they slide past eachother without popping or jumping off
            else
            {
                SeparateSpheres(i, j, excessOverlap, m_separationFactor);
            }
        }
    }
}
```

### Artifact Improvements
* **Improved Software Architecture and Organization:** I refactored the existing implementation to improve the separation of concerns (SOC), reduce redundancies, and improve maintainability. I also introduced helper classes, including WaxSphereGenerator, LavaLampData, and TaperedCylinderHelper, while removing all hardcoded placement values in favor of mathematically derived values, ensuring procedural object placement.
* **Implemented Modular Simulation Structures:** I implemented a dedicated WaxSphereSimulation class, WaxSphere struct, and a shared collection of sphere instances to centralize simulation management. I also utilized read-only properties, reusable helper methods, and a dynamically sized list to improve organization, reduce memory overhead, and simplify sphere management.
* **Implemented Physics-Based Simulation:** I integrated real-world mechanical physics, thermodynamics, and fluid dynamics concepts to simulate temperature-dependent density, buoyancy, gravity, acceleration, viscous drag, and velocity. Additionally, I implemented horizontal oscillations using sine waves and linear interpolation to improve the realism of the sphere movements.
* **Developed Collision Detection and Resolution Algorithms:** I implemented an iterative brute-force collision detection and resolution algorithm supporting sphere-to-sphere and sphere-to-wall collisions, as well as sphere merging and separation/repositioning behavior. With this, I incorporated positional corrections, collision normal calculations, and velocity dampening to ensure smooth collision resolutions.
* **Implemented Sphere Merging and Separation:** I developed algorithms to merge overlapping spheres by combining their physical properties, including their mass, volume, temperature, and scale values. With this, I introduced additional restrictions to regulate sphere merging, prevent excessive sphere growth, and keep the spheres within the lamp's boundaries.
* **Improved Simulation Performance and Verified Algorithmic Complexity:** After implementing all enhancements and performing functional testing within Unity, I developed automated performance tests using Unity's Testing Framework to evaluate the simulation across varying sphere counts, both with and without merging enabled. 

*<b>Simulation Performance With a Varying Number of Spheres</b>*

|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Number of Spheres | Merging Enabled | Total Pairwise Checks Possible | Average Time Per Step (ms) | Theoretical Asymptotic Growth Ratio | Theoretical Exact Operation Growth Ratio | Measured Growth Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 5 | FALSE | 10 | 0.004 | 1.000 | 1.000 | 1.000 |
| 10 | FALSE | 45 | 0.011 | 4.000 | 4.500 | 2.862 |
| 15 | FALSE | 105 | 0.023 | 2.250 | 2.333 | 2.078 |
| 30 | FALSE | 435 | 0.075 | 4.000 | 4.143 | 3.219 |
| 60 | FALSE | 1770 | 0.271 | 4.000 | 4.069 | 3.635 |
| 100 | FALSE | 4950 | 0.721 | 2.778 | 2.797 | 2.658 |
| 200 | FALSE | 19900 | 2.871 | 4.000 | 4.020 | 3.980 |
| 5 | TRUE | 10 | 0.003 | 1.000 | 1.000 | 1.000 |
| 10 | TRUE | 45 | 0.007 | 4.000 | 4.500 | 2.134 |
| 15 | TRUE | 105 | 0.013 | 2.250 | 2.333 | 1.811 |
| 30 | TRUE | 435 | 0.044 | 4.000 | 4.143 | 3.351 |
| 60 | TRUE | 1770 | 0.169 | 4.000 | 4.069 | 3.818 |
| 100 | TRUE | 4950 | 0.545 | 2.778 | 2.797 | 3.225 |
| 200 | TRUE | 19900 | 2.420 | 4.000 | 4.020 | 4.438 |

**Formulas:**
* **Total Pairwise Checks:** <i>n</i>(<i>n</i> − 1) / 2
* **Theoretical Asymptotic Growth Ratio:** (<i>n</i><sub>2</sub><sup>2</sup>) / (<i>n</i><sub>1</sub><sup>2</sup>)
* **Theoretical Exact Operation Growth Ratio:** [<i>n</i><sub>2</sub>(<i>n</i><sub>2</sub> − 1) / 2] / [<i>n</i><sub>1</sub>(<i>n</i><sub>1</sub> − 1) / 2]
* **Measured Growth Ratio:** time(<i>n</i><sub>2</sub>) / time(<i>n</i><sub>1</sub>)

The empirical results of this analysis confirmed the expected quadratic (O(n<sup>2</sup>)) time complexity while demonstrating efficient execution within the intended 5-15 sphere range. As demonstrated in the above table, as the sphere counts approached the 60-200 range, due to a higher frequency of collisions, the measured growth ratio very closely followed the expected quadratic growth. For example, doubling the number of spheres from 100 to 200 resulted in measured ratios of 4.438 and 3.980, reflecting the performance with and without merging enabled, respectively. When compared to the theoretical asymptotic and exact operation growth ratios of 4.000 and 4.020, it is clear that these values closely align with the expected quadratic time complexity for the collision detection and resolution algorithm. 

For the intended 5-15 sphere range, however, the simulation remained efficient. For example, the simulation averaged only 0.003-0.013ms per simulation step with merging enabled and 0.004-0.023ms without merging, demonstrating highly efficient execution times well below Unity's default FixedUpdate timestep of 20ms. In addition, using Unity's Profiler tool, I confirmed that the simulation produced no visible heap allocations during execution, further verifying the efficiency of this implementation. 

Alternative approaches such as sweep and prune or spatial partitioning, while preferable for larger applications and simulations involving larger environments, would be counterproductive for this implementation. Introducing a spatial grid, hash set, or octree would introduce additional architectural complexity and potentially reduce the efficiency of the simulation by requiring per-frame bounding box updates and runtime heap allocations. Therefore, despite the performance gains for larger applications, the current brute-force collision detection approach remains the optimal implementation for a simulation of this caliber.

### Demonstrated Skills
* **Software Architecture and Object-Oriented Design:** These improvements demonstrate my ability to evaluate existing software architectures and implement modular, data-driven, reusable, and maintainable solutions through a separation of concerns (SOC), encapsulation, and appropriate class and data structure designs. 
* **Data Structures and Algorithm Design:** These improvements demonstrate my ability to evaluate computational requirements, memory overhead, and performance trade-offs when determining appropriate data structures and implementing iterative algorithms. 
* **Physics-Based and Mathematical Programming:** These improvements demonstrate my ability to research, understand, and apply mathematical principles, physics, thermodynamics, and fluid dynamics to develop realistic computational solutions.
* **Algorithmic Problem-Solving and Optimization:** These improvements demonstrate my ability to design and implement collision detection, collision resolution, merging, and separation algorithms while considering computational efficiency and memory constraints.
* **Performance Analysis and Testing:** These improvements demonstrate my ability to develop automated performance tests, analyze empirical data, compare measured performance against theoretical time-complexity predictions, and use profiling tools to evaluate memory overhead and execution efficiency.
* **Technical Research and Independent Development:** These improvements demonstrate my ability to research unfamiliar technical concepts, evaluate alternative implementation approaches, and independently develop computational solutions that balance theoretical accuracy, realistic performance, and visual quality.

![Centered image](/assets/images/orthographic_view.png){: .align-center}

### Course Outcome Achievement
The initial goal for this enhancement was to achieve course outcomes 2, 3, and 4. These outcomes involve the delivery of professional technical communication and the use of algorithmic principles and innovative skills, tools, and techniques in the design of computational solutions. Course outcome 2 was previously addressed through my oral code review, first enhancement narrative, and the use of thorough file header and C# documentation comments throughout enhancement one. This enhancement further achieves this outcome through the continued use of embedded C# documentation comments and thorough file header documentation.

Similarly, course outcome number 3 was initially addressed through the implementation of procedural generation logic through mathematical, rule-based algorithms, as well as the implementation of a generic asset loading method using a loop-based algorithm. This second enhancement, however, further demonstrates my achievement of this outcome through the use of a physics-based fluid-like collision detection and resolution algorithm. In addition, the performance, efficiency, and time complexity evaluations and trade-off analyses above demonstrate my ability to manage the trade-offs involved in design choices, further illustrating my achievement of this outcome.

Course outcome number 4 was similarly addressed through my use of innovative techniques, skills, and tools in the migration of the original artifact from OpenGL to Unity, which necessitated the use of modern graphics tools and pipelines. This second enhancement, however, further demonstrates my achievement of this outcome through the combination of concrete and abstract physics-based concepts and 3D collision detection logic. This combination of thermodynamics, fluid dynamics, mechanical physics, and abstract concepts demonstrates my ability to design computing solutions using innovative tools and techniques. This is further supported through my use of the automated Unity Testing Framework in evaluating the simulation performance and efficiency.

In addition, both this enhancement and the first enhancement demonstrate my competency with course outcome number 5. During the completion of both enhancements, I maintained a security mindset, implementing defensive programming and memory optimization techniques. For example, my first enhancement implementation demonstrated encapsulation, privacy, and resource integrity through the use of limited variable scopes and access modifiers, shared object instances, Unity recommended error handling methods, and improved modularity. This enhancement further demonstrates these considerations through the continued use of such concepts, as well as the use of exception-safe library methods, class properties as opposed to member variables, and read-only type modifiers. 

The use of limited variable scopes, access modifiers, and read-only type modifiers prevents unintentional alterations to application data and object states, ensuring application and resource integrity, stability, and reliability. Further, the use of shared class and object instances reduces memory overhead, runtime heap allocations, and data and state corruption concerns through global state synchronization and encapsulation. This further improves the application’s resource integrity, as well as scalability, maintainability, reusability, and testability. Furthermore, the use of proactive conditional checks and log-based error handling prevents escalating errors and exceptions, while abstracting implementation details and providing reliable audit logs for error resolution. Similarly, the use of exception-safe library methods mitigates runtime exception handling and stack unwinding concerns, improving application performance, reliability, and stability. Finally, the use of properties as opposed to member variables within the LavaLampData class provides improved access control, data validation, and data integrity capabilities by preventing unintentional alterations to shared simulation data.


### Enhancement Reflection
#### What I learned
* **Dynamic 3D Graphics Simulations and Animations:** I gained experience implementing dynamic 3D graphics and physics-based simulations/animations, building upon my existing knowledge regarding 2D collision detection.
* **Fluid Dynamics and Thermodynamics:** To produce more realistic behavior, I researched the physics of real-world lava lamps. From this, I developed an understanding of buoyancy, viscous drag, density, thermal expansion, and temperature-dependent behavior, particularly in relation to the movement of lava lamp wax.
* **Real-World Physics and Abstract Implementations:** From this experience, I learned that accurately recreating real-world physics does not necessarily produce visually realistic simulations. Rather, combining concrete physics calculations with abstract concepts often produces more convincing results.
* **Fluid-Like Behavior:** I learned how to simulate fluid-like behavior using combinations of basic concepts such as sphere-sphere overlap, velocity, and temperature thresholds, as well as timed delays, resulting in smoother and more realistic movement.
* **Sine Wave Oscillation:** In recreating semi-realistic lava lamp behavior, I learned how to simulate horizontal oscillations using sine waves. This process also highlighted the trade-offs between utilizing additional variables and managing memory overhead.
* **Collision Resolution and Positional Corrections:** I learned how projecting objects along their collision normals can result in smoother, gliding motions, as opposed to abrupt positional corrections. In improving the collision resolution behavior, I also gained experience with using fixed timestep sub-steps and velocity dampening to produce smoother behavior improved collision stability.
* **Automated Performance Testing:** I gained experience with the development of automated performance tests using Unity's Testing Framework and Test Runner tool to empirically evaluate and verify the theoretical time-complexity predictions for the collision detection and resolution algorithm.
* **Research and Computational Problem-Solving:** This experience improved my ability to research unfamiliar concepts, evaluate existing implementations, and adapt techniques from various approaches and concepts to produce computational solutions that meet specific project requirements.

#### Enhancement Challenges
* **Balancing Realistic Physics With Visual Behavior:** I attempted to recreate real-world lava lamp physics too literally, which introduced unexpected performance and behavioral issues. Resolving such issues required a balance between theoretical physics calculations and abstract implementations to produce more visually realistic results.
* **Preventing Excessive Sphere Merging:** Initially, the spheres were merging too frequently and quickly, producing bouncy behavior rather than fluid-like movement. I addressed this through the implementation of multiple merge conditions and timed delays, effectively regulating sphere interactions.
* **Managing Sphere Sizes and Lamp Boundaries:** Repeated sphere merging resulted in some spheres exceeding the lava lamp's boundaries due to an incorrectly calculated maximum sphere radius. I addressed this issue by correcting the radius calculation, implementing positional clamping within the lamp's inner walls, and preventing merges that would exceed the permitted size.
* **Implementing Consistent Horizontal Oscillations:** The sine wave oscillations initially caused carbonation-like movement as the initial parameters were excessive for my scene's relatively small environment. Resolving this issue required repeated experimentation, which also revealed that the oscillation calculations had been overwriting the positional corrections given to spheres upon collision separations. I resolved this additional issue by introducing separate horizontal positional attributes representing the spheres' oscillation centers.
* **Preventing Unnatural Collision Behavior:** The initial collision resolution functionality caused the spheres to appear as though they were bouncing off one another and the lamp walls. While projecting the spheres along their collision normals provided significant improvements in this area, additional experimentation with fixed timestep sub-steps and velocity dampening was necessary to produce smoother sphere-to-sphere collision resolutions.
* **Finding Appropriate Merging Conditions:** To reduce the frequency and abruptness of the initial merging behavior, multiple merge conditions were implemented. Initially, however, such conditions were too restrictive and resulted in very few merges. While less restrictive conditions resulted in appropriate merge frequencies, I preferred the visual appearance of the simulation without merging behavior. As such, I addressed this behavior by implementing a user-controlled toggle button that allows users to enable to disable sphere merging. 


## Future Improvements
* **Sphere Deformation:** Sphere deformation logic could be implemented to allow the wax spheres to compress, elongate, and morph as they move and interact with one another. This would produce more realistic fluid-like behavior for the melted wax.
* **Merged Sphere Splitting:** In addition to separating colliding spheres, this simulation could be improved through additional functionality that allows larger spheres to split into multiple smaller spheres. This would provide more realistic wax behavior as the spheres heat up and move throughout the lamp.
* **More Advanced Fluid Simulation:** More advanced techniques such as metaballs or custom shaders could be implemented to produce smoother transitions between spheres and improve the visual appearance of the liquid wax.
* **Enhanced Sphere Interactions:** The existing merging and separation conditions could be expanded to support more complex interactions between spheres, including deformation during merging and more natural separation and splitting behavior.
* **Conformation to Lamp Shape:** Additional functionalities could be implemented to allow the spheres to deform and visually conform to the lamp's shape upon reaching the top or bottom of the glass cylinder.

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
* Interactive camera controls
* User-controlled merge behavior
* User-controlled simulation reset behavior
