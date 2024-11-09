## Background

It's been about a week since I started working on the device modeling for this project. The main goal? To create a flexible and extensible framework that allows me to instantiate elements (e.g., transistors and passives) and simulate them in a variety of ways.

The idea is to build a solid foundation that will allow the simulator portion of this project (upcoming) to query elements for their operating conditions. Additionally, the framework should enable me to model both active and passive components. For now, I’m focusing on getting the basic transistor modeling up and running. These are traditionally called MOSFETs, but in the code, they're referred to as PlanarFETs.

<br>

## Defining the Goals

The vision for this project is to support different types of simulations:

* **Quiescent**: Evaluating the steady-state behavior of circuits.
* **Transient**: Simulating how circuits respond over time to changing inputs.
* **Power**: Estimating dynamic power consumption during switching events.

I wanted to design the framework to be extensible, so that adding new circuit elements later on would be simple and straightforward. To accomplish this, the simulator should only need to differentiate between whether an element is passive or active. This means it should interface with all circuit elements through abstract methods, without needing direct knowledge of the underlying modeling data or constants.

<br>

## Implementation Details

### Device Class

At the core of the simulator, I’ve set up a device class that represents a single transistor. This class is responsible for storing simulation-specific variables (e.g., terminal voltages) and interfacing with the model to retrieve device-specific parameters, such as `I_d`, `g_m`, and capacitances.

The device class is designed to be lightweight. It doesn’t perform any heavy calculations itself; instead, it calls functions from the model namespace to handle all the computation. Here’s the basic idea:

* The device class stores the terminal voltages, such as `Vgs` (gate-source voltage) and `Vds` (drain-source voltage).
* When a simulation method (like transient analysis) needs data, the device class simply calls the relevant functions from the model to get the corresponding metrics.
* This makes the device class trivial to extend for future devices, whether they are different types of FETs or entirely different active components, as long as the model has the access functions named correctly.

### The Model File

The heavy lifting is done in the model file, which essentially acts as my technology file. It contains namespaces that define all the technology-specific parameters and functions for calculating element behaviors.

Here’s how I’ve structured it:

* **Namespaces**: Each technology (like planar FETs, FinFETs, etc.) gets its own namespace. For now, I’m focused on the PlanarFET namespace, but the idea is to add more down the line as I introduce additional elements.
* **Model Variables**: Within each namespace, I’ve defined all the technology-dependent values specific to that device. For the PlanarFET, these include variables such as mobility (`MUn` for electrons, `MUp` for holes), oxide thickness (`Tox`), threshold voltage (`Vto`), and channel length (`L`).
* **Model Functions**: Each namespace also contains functions that handle the actual calculations for the given element. For example:
  * Calculating drain current (`I_d`) in both the linear and saturation regions.
  * Calculating transconductance (`g_m`) at different operating points.
  * Computing capacitances (`Cgs`, `Cgd`) using the Miller effect approximation.
  * Estimating power consumption based on the current and terminal voltages.

This separation between the device class and the model file makes it easy to update or extend the model without modifying the core device definitions. For instance, if I want to tweak the equation for `I_d` in the saturation region for FinFETs, I only need to adjust the appropriate function in that model's namespace.

<br>

## Challenges and Solutions

### Handling Model Discontinuities Between Linear and Saturation Regions

One of the first challenges I tackled was modeling the transition between the linear and saturation regions of a transistor. Separate formulas exist for PlanarFETs depending on their operating mode, effectively creating a piecewise function. The challenge is that piecwise functions are rarely continuous.

I wanted to achieve a smooth transition from the linear to saturation regions, like the ideal `I_d`/`V_ds` curves seen in textbooks. To accomplish this, I used a sigmoid function to blend the behavior between these regions. The following figure shows a typical sigmoid, a function that transitions from zero to one with a gentle, continuous curve.

![sigmoid-function](https://github.com/user-attachments/assets/3ce51c89-8aa1-4e8c-884b-ba36e5b65d96)

By weighting the two halves of the piecewise function by complementary values of the sigmoid function, a single, continuous curve was made possible. The blending looks like this:

```
f(x) = [sigm(x) * f1(x)] + [(1 - sigm(x)) * f2(x)]
``` 

The goal was to avoid discontinuities in the output when a device transitions between regions. While the sigmoid function smooths out these transitions, it also introduces some error in the modeling accuracy around the transition point. To achieve higher accuracy, I’d have to use a more sophisticated approach, like [charge-based modeling](https://en.wikipedia.org/wiki/Semiconductor_device_modeling), but that’s beyond the scope of this project. For now, I’ve accepted that this is a hobby project, and a bit of approximation is perfectly fine.

<br>

### Setting Up a Comprehensive Testing Framework

Since I had never done unit testing in C++, finding, choosing, and implementing a framework was interesting, to say the least. After much research, I ended up choosing the GoogleTest framework as it seemed robust, had lots of support, and was the first one I was able to successfully implement.

I set up a suite of tests to validate the behavior of my devices in different conditions:
* Cutoff region: Ensuring that the device is off when `Vgs < Vth`.
* Linear region: Modeling the behavior just above the device's threshold with a small `Vds`.
* Almost saturation: Testing edge cases where `Vds ≈ Vgs - Vth`. For this, there were two cases: in linear but almost saturation, and just barely in saturation.
* Deep saturation: Verifying that the device is fully on and operating as expected when `Vds >> Vgs - Vth`.

Additionally, in the unit test fixture, defining and using a namespace alias (`namespace dut = Model::Active`) keeps the test code clean. I also wrote a utility function called `checkAll()` to handle repetitive checks for current, transconductance, and capacitances, since all but the cutoff test cases were checking the same metrics while only varying the input voltages.

<br>

### Verify, Verify, Verify

Because I wanted to ensure that my models matched the textbook curves, I broke out Matlab to plot my models. It took a bit of refreshing my memory, but it didn’t take too long (considering that the majority of my master’s thesis was done in Matlab). Plotting the models in Matlab ensured that my models aligned with real-world behavior, helping catch discrepancies early in the development process.

After plugging in all my model variables and functions, I fed it a range of `Vgs` and `Vds` values and plotted the results. This initially showed that my models weren't quite right, but after a few small tweaks, everything looked spot on.

<br>

## Next Steps

Now that I have a solid starting point for my active device models, I’m excited to expand the framework. Here’s what’s next:

* Begin work on the simulator, specifically the quiescent mode, to start ironing out the simulator-element interactions.
* Add support for passive elements like resistors and capacitors to round out the model.
* Get carried away with feature creep and never actually finish the project!

The goal is to keep this framework flexible so that I can easily extend it as I explore more complex elements and simulation types. For now, I’m just enjoying the process of figuring it all out.
