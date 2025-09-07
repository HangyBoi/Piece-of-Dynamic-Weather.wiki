# Learning Outcome 1: Foundational Research in VFX Graph

> I will conduct a focused study on Unity's VFX Graph, exploring its node-based system, GPU particle simulation capabilities, and integration with Shader Graph... My research will specifically target techniques for creating dynamic environmental effects... I will analyze how such effects are implemented in existing games, deconstructing examples of wind systems, tornado/vortex effects, and lightning...

---

### Approach and Key Discoveries

My journey into VFX Graph began with a direct, hands-on approach. Rather than starting with the more basic Particle System, I dove straight into VFX Graph to understand its capabilities for high-density, GPU-accelerated effects. This "trial-by-fire" method was challenging but quickly revealed the immense power of the node-based workflow. A key early discovery was the importance of understanding core particle principles (spawning, lifetime, velocity, forces), which became a parallel thread of study throughout the project.

### Deconstructing Techniques

The research phase focused heavily on deconstructing practical examples from tutorials by leading VFX artists, most notably [Gabriel Aguiar](https://www.youtube.com/@GabrielAguiarProd). This involved not just watching, but actively replicating the core logic for key phenomena:

*   **Swirling Motion:** Understanding how to use nodes like `Vector Field` and forces like `Attractor` and `Add Velocity (Rotation)` to create the foundational swirling motion required for a vortex.
*   **Turbulence and Noise:** Learning how `Turbulence` and `Periodic Total Time` nodes can be used to break up rigid, predictable particle movement and introduce natural, chaotic flow—essential for realistic wind, rain, and lightning.
*   **Particle Trails:** Investigating techniques for generating trails from particles to create the visual language of fast-moving wind gusts and lightning bolts.
*   **Exposing Parameters:** A crucial discovery was the ability to expose graph properties to the Inspector. This laid the groundwork for the dynamic control system planned in Learning Outcome 3.

[INSERT SCREENSHOT OF AN EARLY PROTOTYPE OR A COMPLEX NODE GRAPH FROM A TUTORIAL YOU RECREATED]
*Caption: An early prototype focusing on achieving a basic vortex motion.*

### Visual Language

Analysis of existing games and media showed that powerful weather effects are built in layers. A tornado isn't just a funnel; it's a core vortex, orbiting debris, a ground-level dust cloud, and surrounding chaotic winds. This layered approach became the guiding principle for the creation phase in Learning Outcome 2.