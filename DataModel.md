# Data Model

On these pages, the data model is documented.

Each object has properties which are documented as follows:

 * **name** (Type): Description.

Sometimes the default value is specified after the description.
After the list of properties, an example of JSON object is given.

---

## General Types

Generally speaking, the data model consits of object that are POJOs serialized to [JSON](http://json.org/) utilizing [Gson](https://github.com/google/gson).
Thus Java type defintions are mapped to JSON ones, based on Gson's rule set. However, to be clear the vanilla (i.e. standard) types are defined in the following.

### Decimal (Floating Point Number)

A decimal number as one half, which is written as `0.5`. In VREM and VREP this is treated as a `float` ([Java float](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html) and [C Sharp float](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/float)

### Boolean

A boolean can be `true` or `false`.

### String

A sequence of characters encased in double quotes such as `"example"`. In VREM and VREP this is treated as a [Java String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) and [C Sharp String](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/string) respectively.

### Vector3f

A three dimensional vector consisting of float values. In VREM this is a custom class, in VREP this refers to [Unity3d Vector3](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/Vector3.html).

Be aware of Unity's left handed coordinate system: X Axis to the right, Y Axis up, Z Axis _into_ the screen.

**Properties:**

 * **x** ([Decimal](https://github.com/dbisUnibas/virtual-exhibition-presenter/wiki/DataModel#vector3f)): The vector's x value.
 * **y** ([Decimal](https://github.com/dbisUnibas/virtual-exhibition-presenter/wiki/DataModel#vector3f)): The vector's y value.
 * **z** ([Decimal](https://github.com/dbisUnibas/virtual-exhibition-presenter/wiki/DataModel#vector3f)): The vector's z value.

**Example:**

A Vector3f example with arbitrary values. Note even though the y value is an integer, it's written as decimal.

```
{
 "x": 0.5,
 "y": 2.0,
 "z": 4.2151
}
```