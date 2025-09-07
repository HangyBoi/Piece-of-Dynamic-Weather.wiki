# Learning Outcome 2: Creation of Core Dynamic Weather VFX Elements

> I will apply my foundational knowledge to design and create... a Versatile Wind System and a Stylized Vortex/Tornado Effect... I will iterate on these effects, focusing on achieving impactful visuals, clear dynamic responses to parameter changes, and performance considerations.

---

### The Stylized Tornado: A Blend of Art and Code

The tornado was the project's centerpiece, requiring a multi-disciplinary approach that pushed me beyond my comfort zone as an engineer.

*   **3D Modeling & UVs:** Inspired by my research, I understood the tornado needed multiple layers: a core funnel, a bottom ring, and a top ring. I modeled and UV-unwrapped these components from scratch in Blender. This was a daunting task for a non-artist, but the ability to create a custom mesh and then bring it to life with VFX was a mind-blowing realization of the power of a technical art pipeline.

<img width="995" height="622" alt="image" src="https://github.com/user-attachments/assets/3decb044-e474-48d2-bd37-22f348767016" />

*Caption: UV and Wireframe View of the 3D Tornado Model.*

---

*   **Solving a Technical Art Hurdle:** A significant challenge arose with texture application. My custom shader used scrolling noise to create the illusion of rotation. However, procedural noise often created visible seams on the UV edges of my cylindrical meshes. After numerous attempts with different UV layouts and shader-based triplanar mapping, I discovered the solution lay in the texture itself. By using a **tileable** noise texture, I could scroll it diagonally across the UVs, creating a seamless and convincing rotation effect that successfully hid the seams. While a procedural solution might offer more variation, this was a critical, practical solution that allowed the project to move forward.

![tornado_Seam-ezgif com-optimize](https://github.com/user-attachments/assets/b6966caa-4fd3-46b6-ab47-a7a3c1bdacc9)
*Caption: Switching seamless and procedural (defective) textures on the custom 3D model.*

---

### The Versatile Wind System: An Architectural Breakthrough

Creating a believable wind trail effect was one of the most challenging and rewarding parts of the project.

My initial attempts to have particles emit trails were unsuccessful in VFX Graph. The breakthrough came with an architectural redesign: I created a system of invisible "leader" particles that would calculate a complex, turbulent path. These leaders would then trigger GPU events to generate visible, smooth particle strips in their wake. This two-part system was highly performant and produced a rich, organic visual. The final step was to polish this system and expose all key parameters—direction, turbulence, color, and lifetime—to create the truly "versatile" wind system I had planned.

![windTypes_Unity](https://github.com/user-attachments/assets/5fbfd59b-1e7e-4f1e-ad0e-3df9d7b72f90)

*Caption: Top View. Left - Looping Wind, Right - Directional Wind. The final wind trail effect, built on a two-part leader-follower system.*

---

### Atmospheric Enhancements: The Power of Reusability

A key takeaway from this project was the incredible versatility of VFX Graph. Instead of building every effect from scratch, I was able to reuse and adapt my core graphs for entirely new purposes.

*   **Wind to Lightning:** My directional wind trail graph, with significant parameter tweaking—less time, more chaos, and an emissive shader—became the foundation for my procedural lightning strikes.
*   **Fog to Dust:** An early, large-scale fog effect felt too generic. I repurposed it, increasing its density and tying its position to the base of the tornado, effectively transforming it into a turbulent dust cloud.

This modular approach not only saved a tremendous amount of time but also reinforced the power of a well-designed, parameterized system.

<img width="1045" height="589" alt="image" src="https://github.com/user-attachments/assets/4fbdd29b-33c1-4560-be24-311d72dccc1e" />

*Caption: Two identic graphs, two very different effects. The wind system (left) was repurposed to create the lightning (right) by using different values in the exposed parameters.*