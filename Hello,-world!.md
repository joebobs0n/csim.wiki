## Background

Over the last two days, I have done a lot of re-learning C++ since it's been about four years since I've done any C-style coding, and probably close to eight years since I've done any C++ (in my college classes). There's been a lot of google-ing and using Chat-GPT to get the information that I needed, but all-in-all, it's been mostly like riding a bicycle (a lot of crashing and wondering why I am so bad at this now).

A few of the things that have changed significantly since I coded in C++ last was the standard. Even though I'm not certain which version of C++ I used in the pact, I am certain that it was not the C++17 or newer. That is the standard that I am using now since, from what I can find, it seems to be a good base-line standard to use for general projects.

Along with the new standard came lots of new features that I've never used before, such as:
* smart pointers
* anonymous functions
* fluency

While these are very handy, and I honestly love them, they've been a little tricky to learn. Over the last four years, my coding has been almost exclusively Python, shell, and TCL. As such, my current train of coding thought is very different from how C++ functions (statically-typed vs dynamically, braced vs indentation, etc.). In short, this have been a very rewarding and fun process.

<br>

## Goals

### My current goals for the immediate future are:

* Finish my coding framework (supplemental classes and functionality for general use). This includes things like:
  * Commandline argument parsing
  * Logging (printing messages to the screen -- I am particular when it comes to format)
  * Having sufficient exception handling for general cases

### As for this project, I would like to do the following:

* Create a simulator that can consume a spice like file and simulate 
  * When consuming the file, it should be able to identify and load circuits (high-level designs) that consist of sub-circuits (cells).
  * Sub-circuits will be comprised of "devices", which can be either P-type or N-type.
  * The devices will have device-specific modelling:
    * State analysis (simplest)
    * Delay analysis (will need to implement mathematical models for the devices)
    * Power analysis (dynamic/switching power -- doing leakage would be much more difficult as it is largely technology dependent)
  * Provide multiple simulation options:
    * Instantaneous/State based: the simplest as it just evaluates the "logical" state of nets for a given instance in time.
    * Transient: Extension of state based sim since it will be many state sims for multiple "times."
    * Dynamic Power: A further extension of the transient analysis since it will be recording the amount of power that is being consumed during device switching (due to linear/saturation thresholds).

### Other ideas:

  * Allow devices to have multiple models (different technologies) allowing the user to simulate their circuits on different types of FETs
    * Possible options: [planar](https://en.wikipedia.org/wiki/Field-effect_transistor), [fin](https://en.wikipedia.org/wiki/Fin_field-effect_transistor), [gaa](https://en.wikipedia.org/wiki/Multigate_device#GAAFET), maybe even [BJT](https://en.wikipedia.org/wiki/Bipolar_junction_transistor)
    * This could be interesting, especially with respect to dynamic power, though getting mathematical modeling for each may be tricky.
  * Create a GUI for simplified interaction
    * Could add a place/tab for a spice editor, simulation configurations, and results viewer (graphs/tables)

<br>

## Conclusion

All-in-all, I am excited to be working on this as I think that it could be a lot of fun. Yes, I know that this simulator is extremely simple compared to the EDA tools that exist (heck, even compared to something like LTSpice), but I'm not doing it because I want to fill some hole in the market; I'm doing it because I think it'll be fun.

I will attempt to continue this dev blog as I work on the project. I'll write down my thought process, problems that I run into, what I think that I did was clever, etc. Hope you have fun following along.