This page gives an overview of all interfaces in Advanced Atmosphere Tools: Redux and what they do under the hood. This is intended for anyone who wants to add a custom module to Advanced Atmosphere Tools: Redux.

## General Notes

All interfaces fall into one of four categories:
- Base
- Fractional Modifier
- Flat Modifier
- Standalone

Base and Flat Modifiers must return a value of a specific unit. Fractional Modifiers are unitless, as they modify the Base value by a given fraction. (for instance, a returned fractional modifier of -0.1 would result in a 0.9 multiplier to the Base value). Standalone objects return a different value.

A body can only have one module implementing a given `Base` or `Standalone` interface, while it can have several modules of a given `Fractional Modifier` or `Flat Modifier` interface. 

Base, Fractional Modifiers, and Flat Modifiers all interact with each other to reach a final output. That output is as follows:
```
Final Value = (Base * (1 + sum of Fractional Modifiers)) + (sum of Flat Modifiers)
```

On top of that, all interfaces inherit from an `IBaseAtmosphereData` Interface, which enforces having an `Initialize()` function in each object, though you may leave this function empty if you do not need to use it.
```cs
public interface IBaseAtmosphereData
{
    void Initialize();
}
```

## Wind
```cs
public interface IWindProvider
{
    Vector3 GetWindVector(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
Use this interface if you want to add wind to the celestial body. The return value is a `Vector3` struct where each of the three components is in meters per second (m/s).
- The `x` component corresponds to northward wind
- The `y` component corresponds to upwards wind
- The `z` component corresponds to eastward wind

This interface is considered a `Flat Modifier`.

## Pressure
```cs
public interface IBasePressure
{
    double GetBasePressure(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFractionalPressureModifier
{
    double GetFractionalPressureModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFlatPressureModifier
{
    double GetFlatPressureModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
These three interfaces modify Pressure. The expected unit for Pressure is in kilopascals (kPa).

If no `Base Pressure` module has been added to the data storage, the body's `pressureCurve` will be used as the Base.

## Temperature

KSP uses a system for temperature where a Base temperature is modified using an Offset that is calculated based on four factors:
- Latitude, all-time (LatitudeBias)
- Latitude, based on time of day (LatitudeSunMult)
- True Anomaly (AxialTemperatureSunBias & AxialTemperatureSunMult)
- Eccentricity (EccentricityBias)
The four values returned from those factors are summed together to get the temperature Offset. The Offset is then multiplied by a value based on the altitude.

### Basic Temperature
```cs
public interface IBaseTemperature
{
    bool DisableLatitudeBias { get; }
    bool DisableLatitudeSunMult { get; }
    bool DisableAxialSunBias { get; }
    bool DisableEccentricityBias { get; }
    double GetBaseTemperature(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFractionalTemperatureModifier
{
    double GetFractionalTemperatureModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFlatTemperatureModifier
{
    double GetFlatTemperatureModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
These three interfaces control the Base Temperature of the body, before any offsets are applied. The expected unit for temperature is Kelvin (K).

If no `Base Temperature` module has been added to the data storage, the body's `temperatureCurve` will be used as the Base.

The four properties on the `Base Temperature` interface allow the module to disable different aspects of the temperature offset if the `Base Temperature` module itself accounts for them. For instance, you may want to disable the `LatitudeBias` offset if your Base Temperature module already varies with latitude. Your Base Temperature module can disable any, all, or none of the offset components

### Temperature Offset
```cs
public interface IFractionalLatitudeBiasModifier
{
    double GetFractionalLatitudeBiasModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFractionalLatitudeSunMultModifier 
{
    double GetFractionalLatitudeSunMultModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFractionalAxialSunBiasModifier
{
    double GetFractionalAxialSunBiasModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFractionalEccentricityBiasModifier
{
    double GetFractionalEccentricityBiasModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
These four interfaces modify the values coming out of the aforementioned Temperature Offset equation. 

## Molar Mass
```cs
public interface IBaseMolarMass
{
    double GetBaseMolarMass(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFlatMolarMassModifier
{
    double GetFlatMolarMassModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
These two interfaces modify the Atmosphere Molar Mass of the body. The expected unit for Molar Mass is kg/mol (not g/mol).

You may want to use modules implementing one or both of these interfaces if the atmospheric composition of the body changes substantially in different areas of the body or at different altitudes.

## Adiabatic Index
```cs
public interface IBaseAdiabaticIndex
{
    double GetBaseAdiabaticIndex(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}

public interface IFlatAdiabaticIndexModifier
{
    double GetFlatAdiabaticIndexModifier(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
These two interfaces modify the Atmosphere Adiabatic Index of the body. Adiabatic Index is unitless (though it is always between 1 and 1.67). I suggest you look up exactly what it is and what its implications are.
 
You may want to use modules implementing one or both of these interfaces if the atmospheric composition of the body changes substantially in different areas of the body or at different altitudes.

## Other
```cs
public interface IUnsafeAtmosphereIndicator : IBaseAtmosphereData
    {
        string UnsafeAtmosphereMessage { get; }
        void IsAtmosphereUnsafe(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity, out bool unsafeToBreathe, out bool willDie);
    }
```
This interface returns a pair of boolean values which that can override an atmosphere's breathability (assuming it has oxygen). 
- the first, `unsafeToBreathe`, prevents the kerbal from removing their helmet, but the atmosphere wont kill them if they have already their helmet off. This is meant to provide a safety margin.
- the second, `willDie`, means the kerbal will die if they have their helmet off. setting this to "true" also prevents the kerbal from removing their helmet if they have it on.

The `UnsafeAtmosphereMessage` property can contain a message that gets displayed if either of the unsafe atmosphere checks returns true.

You may want to use a module implementing this interface if you want parts of your atmosphere or your entire atmosphere to not be breathable for kerbals even if the atmosphere contains oxygen.

```cs
public interface IAirIntakeChokeFactor
{
    double GetAirIntakeChokeFactor(double longitude, double latitude, double altitude, double time, double trueAnomaly, double eccentricity);
}
```
This interface returns a value from 0 to 1 that reduces the performance of air intakes in the atmosphere. A value of 0 means the air intake won't have any performance loss, while a value of 1 means that the intake has been completely choked and will not take in any air. 

You may want to use a module implementing this interface if you want to simulate the presence of large particles like ash, soot, or the like that may choke airbreathing engines.