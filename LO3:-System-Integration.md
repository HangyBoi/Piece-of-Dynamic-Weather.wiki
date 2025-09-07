# Learning Outcome 3: Integration and Dynamic Transitions

> I will integrate the created wind system and vortex effect into a small, representative Unity scene... The primary goal will be to showcase their dynamic nature and ability to create a "weather system" feel by orchestrating transitions... This could be achieved via... C# scripting to drive the exposed VFX parameters.

---

The final phase of the project was to transform the collection of individual effects into a single, cohesive, and controllable system.

### The Weather Orchestrator

The heart of the integration is a C# script named `WeatherOrchestrator.cs`. This script acts as the central brain for the entire weather system. Its primary responsibilities are:

1.  **Providing a Master Control:** It exposes a single `stormIntensity` slider (a float from 0.0 to 1.0) in the Inspector.
2.  **Mapping Intensity to Parameters:** In its `Update()` loop, it translates the master `stormIntensity` value into the appropriate values for dozens of individual VFX parameters across all effects (e.g., rain drop rate, tornado scale, wind speed).
3.  **Handling Logic and Transitions:** It manages the activation and deactivation of entire effects based on intensity thresholds (e.g., the tornado only appears when intensity is > 0.2).

[INSERT GIF OF THE INSPECTOR, SHOWING THE `stormIntensity` SLIDER BEING DRAGGED AND THE EFFECTS IN THE SCENE VIEW RESPONDING IN REAL-TIME]
*Caption: The Weather Orchestrator in action. A single slider controls the entire storm.*

### The Code Behind the Storm

Below is a snippet from the `WeatherOrchestrator.cs` script, demonstrating how the `stormIntensity` is used to calculate the `tornadoPower` and then drive the tornado's scale and physics force. This logic is repeated for every controllable parameter in the system.

```csharp
// [Located inside the Update() method]

private void HandleTornadoSystem()
{
    if (tornadoController == null) return;

    bool systemShouldBeActive = isTornadoActive && stormIntensity > tornadoActivationThreshold;

    // Activate / Deactivate the main Tornado GameObject.
    if (tornadoController.gameObject.activeSelf != systemShouldBeActive)
    {
        tornadoController.gameObject.SetActive(systemShouldBeActive);
    }

    if (!systemShouldBeActive) return;

    // Calculate the tornado's power based on how far past its activation threshold the storm is.
    float tornadoPower = Mathf.Clamp01((stormIntensity - tornadoActivationThreshold) / (1f - tornadoActivationThreshold));

    // Control Tornado GameObject Scale
    float currentScale = Mathf.Lerp(minMaxTornadoScale.x, minMaxTornadoScale.y, tornadoPower);
    tornadoController.transform.localScale = new Vector3(currentScale, currentScale, currentScale);

    // Control the Tornado's Script parameters (movement and physics)
    tornadoController.movementSpeed = Mathf.Lerp(1f, maxTornadoSpeed, tornadoPower);
    tornadoController.maxAttractionForce = Mathf.Lerp(0f, maxTornadoForce, tornadoPower);
}
```

### Final Result: A Polished Showcase

By integrating all the effects under a single controller, I successfully created the dynamic transitions I set out to achieve. The final result is a polished video reel that effectively showcases the system's ability to create a compelling and evolving weather event, fulfilling the final deliverable of the project.

[EMBED YOUR FINAL YOUTUBE/VIMEO SHOWCASE VIDEO HERE AGAIN]