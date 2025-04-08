Suppose you have some really specific requirements for what you want to add to your planet, and the included modules just won't cut it. Well, Advanced Atmosphere Tools: Redux allows you to add custom modules to its data storage! This page will show you how to do that.

Note: this section is *very* open-ended because most of it is dependent on what exactly *you* want to make.

## What do you want to add?  

The most important part is figuring out what exactly you want to add. Then, you'll want to figure out which one (or several) of the provided interfaces best fits your needs. I do not recommend using a `Base` interface unless your custom module specifically requires it.

See the Interfaces page for a full list of interfaces and what each one allows you to do. 

## Creating your new module

Now that we have decided what we want to make, and we know what interface(s) are best suited to the task, let's get to creating the module.

For these next few sections, I will be creating a custom `Fractional Pressure Modifier` module as an example.

First, add the `AdvancedAtmosphereToolsRedux` dll file as a reference to your project. Then, import the following namespaces in your .cs file:
```cs
using AdvancedAtmosphereToolsRedux;
using AdvancedAtmosphereToolsRedux.Interfaces;
```
Now, we will create the class itself. Your class must implement whatever interfaces you plan to use. Below is a skeleton for a class that implements the
`IFractionalPressureModifier` interface: 
```cs
using AdvancedAtmosphereToolsRedux;
using AdvancedAtmosphereToolsRedux.Interfaces;

namespace Example
{
    public class ExampleFractionalPressureModifier : IFractionalPressureModifier
    {
        public ExampleFractionalPressureModifier()
        {
            //implementation left blank for this example
        }

        public void Initialize() {} //required function, unused here.

        public double GetFractionalPressureModifier(double lon, double lat, double alt, double time, double trueAnomaly, double eccentricity)
        {
            //implementation left blank for this example
        }
    }
}
```

## Adding your new module to Advanced Atmosphere Tools: Redux

Now that we have created the new module, we need to add it to Advanced Atmosphere Tools: Redux's data storage system. Data in Advanced Atmosphere Tools: Redux is stored on a per-body basis, in a class titled `AtmoToolsRedux_Data`. To add a module to the data storage system, you must therefore specify what body the module is for. Using the example above once again, here's how we would input our new module:
```cs
ExampleFractionalPressureModifier modifier = new ExampleFractionalPressureModifier(); //create an instance of the class
AtmoToolsRedux_Data.AddFractionalPressureModifier(modifier, "Kerbin"); //using Kerbin for this example
```
Note: All `Add` and `Set` functions will accept either the name of the body (`string`) or a reference to the body object (`CelestialBody`) as the second argument

### Parsing Configs

All of the modules I have written utilize the Kopernicus Parser to parse data and add the modules to Advanced Atmosphere Tools: Redux's data storage system. I highly recommend using this if you do not want to maintain your own config parser, though depending on what you are planning to do, you may decide that using your own config parser (or perhaps none at all) may be better for you.

