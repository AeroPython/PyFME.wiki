# Welcome to the PyFME wiki!

**PyFME** :rocket: :airplane: stands for **Py**thon **F**light **M**echanics **E**ngine. 

The purpose behind PyFME is to build a library that simulates the motion of an aircraft in the air, and to do so the modeling of all the physics involved in flying is carried out. The following folders can be found in the [source code](https://github.com/AeroPython/PyFME/tree/master/src/pyfme):
* [aircraft](https://github.com/AeroPython/PyFME/tree/master/src/pyfme/aircrafts) (fixed-wing). An [aircraft class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/aircrafts/aircraft.py) has been defined and the current workbench is the [Cessna 172](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/aircrafts/cessna_172.py), while the previous Cessna 310 model and the ball are deprecated. As of the v0.1, the aircraft class includes:
 1. an **aerodynamic** model obtained with [DATCOM](https://github.com/AeroPython/PyFME/tree/master/data) and old school Roskam procedures 
 2. a **propulsion** model calculated with JavaProp
* [environment](https://github.com/AeroPython/PyFME/tree/master/src/pyfme/environment), where the following models can be found:
 1. an [atmosphere class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/environment/atmosphere.py) implemented for the ISA1976
 2. a [gravity class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/environment/gravity.py) with a few models (the simplest one is been currently used)
 3. a [wind class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/environment/wind.py) to add a constant effect or simulate gusts (not used yet)
 4. an [environment class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/environment/environment.py), which amalgamates the previous ones
* [models](https://github.com/AeroPython/PyFME/tree/master/src/pyfme/models), which contains:
 1. a [constants](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/models/constants.py) file
 2. the **Flight Dynamics equations** ([euler_flat_earth](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/models/euler_flat_earth.py)) that govern the motion of the aircraft defined as functions
 3. the [systems](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/models/systems.py) file, with classes and methods that integrate the above equations and computes the state vector using a [Runge-Kutta](https://docs.scipy.org/doc/scipy-0.18.0/reference/generated/scipy.integrate.ode.html#id1) 4(5)
* [utils](https://github.com/AeroPython/PyFME/tree/master/src/pyfme/utils), which contains the following tools:
 1. [altimetry](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/utils/altimetry.py) functions
 2. [anemometry](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/utils/anemometry.py) functions
 3. [coordinates](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/utils/coordinates.py) functions to change coordinates between different systems of reference
 4. [input_generator](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/utils/input_generator.py) functions that simulate the input from a pilot's joystick
 5. [trimmer](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/utils/trimmer.py), which helps to adequate the aircraft initial conditions to the desire attitude and flight pattern

* and **last but not least**, the proper [simulation defined as a class](https://github.com/AeroPython/PyFME/blob/master/src/pyfme/simulator.py) that represent the heart of PyFME :heart:

The code was recently refactored in order to apply OOP principles. It might (or should!) change in the near future, and it is our intention to keep up with the progress and have updated tests for all models and methods.

## What PyFME does:
* aerodynamics characterization of a fixed-wing aircraft
* simulation of the environment (wind, temperature, density, etc.)
* simulation of the pilot's input as steps, ramps or doublet
* integration of the Euler equations of motion (flight!)
* visualization of the output data

## What we want PyFME to do:
### Near future
* quaternions
* work with Flight Gear (RTS, joystick) :joystick:
* modelization of actuators (surface controls) and throttle response
* modelization of different types of engine and fuel consumption

### Long term
* simulation of variable geometry, maybe with a CFD approach like VLM to calculate the changing aerodynamics behaviour
* supersonic and hypersonic flight :rocket:
* autopilot and SAS (Stability Augmentation Systems, like yaw damping)

## Don't hesitate to contact us if you want to participate! :metal: 
[http://telegram.me/AeroPython](http://telegram.me/AeroPython)

[https://groups.io/g/aeropython](https://groups.io/g/aeropython) :email: 

# This wiki contains:

:rocket: What do I need to start collaborating? [[ES](https://github.com/AeroPython/PyFME/wiki/%C2%BFQu%C3%A9-necesito-para-empezar%3F)]

:octocat: Information about our [workflow](https://github.com/AeroPython/PyFME/wiki/Propuesta-de-flujo-de-trabajo).

:memo: Some coding rules and conventions such us [pep8](https://github.com/AeroPython/PyFME/wiki/Code-quality), and our [list of symbols](https://github.com/AeroPython/PyFME/wiki/Symbols-list).

:date: Our meeting minutes:

   * [Meeting 1](https://github.com/AeroPython/PyFME/wiki/Reuni%C3%B3n-1)
   * [Meeting 2](https://github.com/AeroPython/PyFME/wiki/Reuni%C3%B3n-2)
   * [Meeting 3](https://github.com/AeroPython/PyFME/wiki/Reuni%C3%B3n-3)
   * [Meeting 4](https://github.com/AeroPython/PyFME/wiki/Reuni%C3%B3n-4)
   * [Meeting 5](https://github.com/AeroPython/PyFME/wiki/Reuni%C3%B3n-5)

---

Coming soon:

:question: FAQs.

:round_pushpin: Roadmap.

:shipit: Developer's guide.
