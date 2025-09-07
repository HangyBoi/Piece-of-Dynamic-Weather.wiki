# Learning Outcome 1: Research & Foundation

> I will conduct a focused study on Unity's VFX Graph... My research will specifically target techniques for creating dynamic environmental effects... I will analyze how such effects are implemented in existing games, deconstructing examples of wind systems, tornado/vortex effects, and lightning...

---

### Approach: Navigating a Niche Technology

My journey into VFX Graph began with a direct, hands-on approach. I intentionally bypassed Unity's older Particle System to immerse myself in the modern, GPU-driven workflow. This proved to be a significant challenge. VFX Graph is a relatively new and niche specialization within Unity development, which meant that high-quality learning resources were scarce. The learning process became a cycle of exploring official Unity projects, scouring forums, and deconstructing the work of other artists to understand the fundamental principles and terminology.

### Deconstructing Professional Examples

Without a clear, linear learning path, the most effective method was to deconstruct existing professional work. I analyzed countless videos from VFX artists on YouTube and studied the environmental effects in games like *Outer Wilds*, *Peak* and *Genshin Impact*, which make extensive use of large-scale, stylized weather.

![outerWildsTornado-ezgif com-optimize](https://github.com/user-attachments/assets/749b7ee8-afc2-45a9-a3d6-37ce4f486505)
*Caption: Analyzing the tornado anatomy in 'Outer Wilds' was key to understanding their visual construction.*

![tornado_peak-ezgif com-optimize](https://github.com/user-attachments/assets/0d421624-e29b-41a8-99de-a378d12bc1ac)
*Caption: Analyzing the layered tornado effects in 'PEAK' was my key approach in creating the final VFX.*

This deconstruction process was not just about imitation; it was about translation. Often, I would find a technique demonstrated in the older Particle System and take on the proud challenge of re-engineering it within the node-based logic of VFX Graph.

---

### Key Technical Discoveries

Through this research, several core techniques became foundational to the project:

*   **Layered Construction:** Professional effects are rarely monolithic. A tornado is a combination of a core funnel, orbiting debris, a ground-level dust cloud, and ambient winds. This layered philosophy became the blueprint for my own effects.
*   **Motion through Noise and Forces:** I learned to harness `Turbulence`, `Vector Fields`, and various force nodes to transform simple particle emitters into chaotic, organic phenomena essential for wind and storms.
*   **Shader Graph Integration:** A major discovery was the ability to drive VFX particle appearances with custom shaders. Having focused my previous portfolio on Shader Graph, this was an exciting revelation. It meant I could consolidate my existing skills and push the visual uniqueness of my effects even further by creating custom materials that react to the particle system. This integration of two complex systems became a cornerstone of my creative process.

<img width="979" height="550" alt="cropped-VFX_SG_GRAPHS" src="https://github.com/user-attachments/assets/446ff5cc-a864-45cf-9e2c-bd9bb6c08480" />

*Caption: Integrating a custom Shader Graph material into a VFX Graph output node to achieve a unique, stylized particle appearance.*