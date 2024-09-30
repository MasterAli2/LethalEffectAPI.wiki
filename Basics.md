# Creating an effect

The way this tool works is that your effect is a class which derives from `BaseEffect`.

`BaseEffect` is a `Monobehaviour` hence you get access to the tools unity provides and the one this tool does to facilitate the creation of your effect.

First of all we are gonna start by creating our class:
```cs
public class ExampleEffect : BaseEffect
{
    public override ulong ID => 12345678910uL;

    public override void Initialize(UnityEngine.GameObject target)
    {
        base.Initialize(target);

        _effectInterval = 1f;
        EffectExecution = EffectExec.All;
    }

    public override void DoEffectInterval()
    {
        base.DoEffectInterval();   
    }
}
```
This is what a basic class with no functionality should look like.

It is somewhat similar to the `EnemyAI` class the game provides as it has a virtual method similar to `DoAIInterval()`

What out current `ExampleEffect` does is define the interval beetween each `DoEffectInterval()` call and define that the effect logic should be ran on all clients.

Heres a table of every member of `BaseEffect` and their use:



## Variables
| Type | Name | Description |
| ---- | ------ | ----------- |
| EffectExec[^1] | EffectExecution | Where the logic is executed |
| ulong | ID | The ID used by the networking |
| float | effectDestructionTimer | How much time the effect has left |
| float | effectDestruction | How much time the effect has |
| bool | doEffectDestruction | Destroy effect on timer end? |
| GameObject | Target | The target of the effect |
| float | effectIntervalTimer | How long before `DoEffectInterval()`
| float | effectInterval | How long is each interval period?
| NetworkObject | networkObject[^2] [^3] | The Target's NetworkObject

> **Note:**  
> Almost all variables are Read-only but have a protected counterpart which can be accessed by `_[nameOfVar]`.
> All important variables are explained in-depth later on.

### `ulong ID`
A thing you MUST do is defining `ID` in your effect class, this variable is used to identify your effect when it is transmited over an RPC.   
Heres an example:

```cs
public override ulong ID => 12345678910uL;
```











## Functions
| Accessibility | Type |       Name       |     Description    |
|:-------------:|:----:|:----------------:|:------------------:|
|    Virtual    | void |    Initialize    | The starting point |
|    Virtual    | void |      Update      |    Unity message   |
|    Virtual    | bool |      Destroy     |   Destroy effect   |
|    Virtual    | void | DoEffectInterval |      The loop      |

> **Note:**  
> Some functions have specific instructions when being overriden.  
> All important functions are explained in-depth later on.



### `Initialize()`

The `Initialize()` function is called when the effect is created, it is similar to `Awake()` or `Start()` but it is recommended to use this instead.

When overriding `Initialize()` you MUST call `base.Initialize(target)`

```cs
public override void Initialize(UnityEngine.GameObject target)
{
    base.Initialize(target); // REQUIRED

    _effectInterval = 1f; // EXAMPLE
    EffectExecution = EffectExec.All; // EXAMPLE
}
```

### `Destroy()`
The `Destroy()` function is called when the effect is destroyed, it is similar to `Object.Destroy()` but it is MANDATORY to use this instead.

If you need to stop the destruction of the effect while something important is happening you can override it to stop it like so:
```cs
public override void Destroy()
    {
        if (condition) return base.Destroy();

        return false;
    }
```

When you call its base function it triggers the destruction so if you want to prevent it you would return false instead.

### Edge cases
A few edge cases exist surrounding functions.

One of them being if you have a function that can be called when the effect is disabled[^4] you need to add the following:

```cs
public void ExampleFunction()
{
    if (_returnNextFrame)
    {
        enabled = false;
        return;
    }

    // rest of the code
}

```
This is because you need to make sure that the function is not called when the effect is disabled.

Obviously this does not apply to some functions such as `OnEnable()`, `OnDisable()` and `OnDestroy()`.

Another edge case is that `OnEnable()` and `OnDisable()` are virtual (for debug reasons) therefor you must override them and call its base function.




[^1]: Is an Enum.   

[^2]: Might be null.    

[^3]: Read-only value.   

[^4]: Example: Unity Messages       
