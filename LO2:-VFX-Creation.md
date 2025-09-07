# Learning Outcome 2: Creation of Core Dynamic Weather VFX Elements

> I will apply my foundational knowledge to design and create two distinct, portfolio-quality dynamic weather VFX using VFX Graph: A Versatile Wind System and a Stylized Vortex/Tornado Effect... I will iterate on these effects, focusing on achieving impactful visuals, clear dynamic responses to parameter changes, and performance considerations.

---

This phase was dedicated to building the individual components of the weather system. Each effect was created as a standalone, controllable asset before being integrated.

### The Stylized Tornado: The Centerpiece

The tornado was the most complex effect and served as the project's hero asset. It was constructed using a layered approach to achieve visual depth and complexity.

*   **Custom 3D Model:** To achieve a unique silhouette, I modeled a stylized funnel mesh in Blender. This was a new skill for me and a great example of blending technical and artistic disciplines.
*   **Shader Graph Integration:** The tornado's core visual identity comes from a custom shader created in Shader Graph. This shader uses noise and gradients to create a swirling, energetic appearance that is applied directly to the particles rendering the tornado's mesh.
*   **Physics-Based Interaction:** A C# script was developed to give the tornado a physical presence, applying an attractive force to surrounding rigidbodies.

[INSERT GIF OF THE TORNADO IN ACTION]
*Caption: The final tornado effect, showcasing its layered visuals and movement.*

[INSERT SCREENSHOT OF THE TORNADO VFX GRAPH]
*Caption: The node graph for the tornado, demonstrating its layered systems.*

### The Versatile Wind System

To create a convincing atmosphere, a robust wind system was essential. I developed two distinct types of wind to serve different purposes:

*   **Directional Wind:** A global effect of fast-moving trails to establish the storm's primary direction and intensity.
*   **Circular Wind:** A localized effect that orbits the tornado, visually anchoring it to its immediate surroundings and enhancing the sense of rotation.

Both systems feature exposed parameters for `Spawn Rate`, `Turbulence Intensity`, and `Trail Lifetime`, fulfilling the goal of a "versatile" system that can be controlled dynamically.

[INSERT GIF OF THE WIND TRAILS FLOWING THROUGH THE SCENE]
*Caption: The directional and circular wind effects working in tandem.*

### Atmospheric Enhancements (Stretch Goals)

Building on the core systems, I created several additional effects to complete the storm scenario, effectively achieving the stretch goals outlined in the original plan.

*   **Dynamic Rain:** A GPU-accelerated rain system capable of rendering tens of thousands of particles, with its intensity and turbulence controlled by the orchestrator.
*   **Procedural Lightning:** Two layers of lightning (high-altitude "sky" lightning and mid-altitude "fork" lightning) that are procedurally generated and triggered based on storm intensity.
*   **Ambient Dust:** A ground-level particle effect that follows the tornado, kicking up debris and adding texture to the scene.

[INSERT A COMPOSITE IMAGE OR SHORT VIDEO SHOWCASING THE RAIN AND LIGHTNING]
*Caption: The complementary rain and lightning effects add significant drama to the atmosphere.*