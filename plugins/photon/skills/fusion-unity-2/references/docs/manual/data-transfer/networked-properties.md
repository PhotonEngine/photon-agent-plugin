---
title: Networked Properties
url: https://doc.photonengine.com/fusion/v2/manual/data-transfer/networked-properties
product: fusion
version: v2
language: en-us
description: "Sync state across clients in Fusion 2 with [Networked] properties: mark fields on a NetworkBehaviour and Fusion replicates and predicts values automatically."
timestamp: 2026-07-21
---

# Networked Properties

## Overview

Networked Properties are properties of a `NetworkBehaviour` derived class that define the networked State of its associated Network Object.

To define a Networked Property, simply add the [Networked] attribute to an auto-property of a `NetworkBehaviour` derived class. This instructs Fusion to automatically generate IL code which connects that properties getter and setter to the State memory buffer of the associated Network Object.


**DO NOT** implement these properties yourself - leave them as auto-properties. If you need any special property handling of your own you will need to wrap them in another property.

```csharp
public class PlayerBehaviour : NetworkBehaviour
{
  [Networked] public float Health { get; set; }
}
```

Typically changes to these states should be made in `FixedUpdateNetwork()` as part of Simulation. This ensures they will behave correctly with client prediction, and changes will be tick accurate when replicated.

NOTE: In Shared Mode there are cases where modifying Network Properties in other timing segments may be viable, such as `Update()` or `FixedUpdate()`.

```csharp
public override void FixedUpdateNetwork()
{
    Health += Runner.DeltaTime * HealthRegen;
}
```


## Allowed Types

The following types are supported by Fusion and can be `[Networked]`:

<table class="table table-centered">
    <tbody>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Blittable Primitives</th>
        </tr>
        <tr>
            <td>byte</td>
            <td>sbyte</td>
            <td>short (Int16)</td>
            <td>int (Int32)</td>
            <td>long (Int64)</td>
        </tr>
        <tr>
            <td>ushort (UInt16)</td>
            <td>uint (UInt32)</td>
            <td>ulong (UInt64)</td>
            <td>float (Single)</td>
            <td>double</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Blittable Unity Struct Types</th>
        </tr>
        <tr>
            <td>Vector2</td>
            <td>Vector3</td>
            <td>Vector4</td>
            <td>Quaternion</td>
            <td>Matrix4x4</td>
        </tr>
        <tr>
            <td>Vector2Int</td>
            <td>Vector3Int</td>
            <td>BoundingSphere</td>
            <td>Bounds</td>
            <td>Rect</td>
        </tr>
        <tr>
            <td>BoundsInt</td>
            <td>RectInt</td>
            <td>Color</td>
            <td>Color32</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">System and User Defined Blittable Types</th>
        </tr>
        <tr>
            <td>Enums</td>
            <td>System Types such as System.Guid</td>
            <td>Structs</td>
            <td>Other INetworkStructs</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Fusion Defined INetworkStructs</th>
        </tr>
        <tr>
            <td>NetworkString&lt;IFixedStorage&gt;</td>
            <td>NetworkBool</td>
            <td>Ptr</td>
            <td>Angle</td>
            <td>TickTimer</td>
        </tr>
        <tr>
            <td>PlayerRef</td>
            <td>PlayerRefSet</td>
            <td>SceneRef</td>
            <td>NetworkId</td>
            <td>NetworkObjectGuid</td>
        </tr>
        <tr>
            <td>NetworkObjectHeader</td>
            <td>NetworkPrefabRef</td>
            <td>NetworkPrefabId</td>
            <td>NetworkRNG</td>
            <td>NetworkButtons</td>
        </tr>
        <tr>
            <td>BitSet64</td>
            <td>BitSet128</td>
            <td>BitSet192</td>
            <td>BitSet256</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td colspan="5">IFixedStorage (_2, _4, _8, _16, _32, _64, _128, _256, _512)</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Network collections</th>
        </tr>
        <tr>
            <td><a href="../fusion-types/network-collections.md#networkarrayt">NetworkArray&lt;T&gt;</code></a> with a maximum <code>Length</code> set using the <code>[Capacity]</code> attribute (defaults to 1)</td>
            <td><a href="../fusion-types/network-collections.md#networkdictionaryk-v">NetworkDictionary&lt;K, V&gt;</a> with a maximum <code>Count</code> set using the <code>[Capacity]</code></td>
            <td><a href="../fusion-types/network-collections.md#networklinkedlistt">NetworkLinkedList&lt;T&gt;</a> with a maximum <code>Count</code> set using the <code>Capacity</code> attribute</td>
            <td colspan="2"><a href="../fusion-types/network-collections.md#networkstringsize">NetworkString&lt;_size&gt;</a> with a maximum <code>Size</code> set using the any of the predefined <code>IFixedStorage</code> types, which are named <code>_X</code>, where X is the size of storage struct <code>_32</code> for example</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Fixed-Size Buffers</th>
        </tr>
        <tr>
            <td class="table table-centered crossheading" colspan="5"><b><i>unsafe</i></b>: such as <code>fixed int MyArray[32]</code></td>
        </tr>
    </tbody>
</table>    


## Networking Fusion Object Types

`NetworkObject` and `NetworkBehaviour` references can be Networked Properties of a `NetworkBehaviour`. (_Note:_ References are not valid in `INetworkStruct`).

Internally, these Networked `NetworkObject` and `NetworkBehaviour` references are converted to `NetworkId` and `NetworkBehaviourId` values.

See [Networking Fusion Object Types](../advanced/networking-fusion-object-types.md)


## Setting Default Values

It is possible to set default values for `[Networked]` properties.

#### Common types

For most common types a simple assignment is sufficient.

```csharp
public class PlayerBehaviour : NetworkBehaviour
{
  [Networked] public float Health { get; set; } = 100;
  [Networked] public NetworkObject DefaultNetworkObject { get; set; } = GameObject.FindGameObjectWithTag("Foo").GetComponent<NetworkObject>();
}
```

#### Collections

[Network Collections](../fusion-types/network-collections.md) such as NetworkArray&lt;T&gt; , NetworkDictionary&lt;K, V&gt; , NetworkLinkedList&lt;T&gt; and NetworkString&lt;_size&gt; require a special syntax. Please refer to the page of the same name for more information.

## Capacity

The `[Capacity]` attribute is used to define the maximum size of `NetworkArray`, `NetworkDictionary`, `NetworkLinkedList`, `NetworkString` and strings.

```csharp
public class MyNetworkBehaviour : NetworkBehaviour
{
  [Networked, Capacity(14)]
  string MyString { get; set; }

  [Networked, Capacity(8)]
  NetworkArray<byte> MyArray { get; }
}
```

## Ref and Ptr

It is possible to set default values for references and pointers by using the appropriate constructors.

```csharp
[Networked] public ref Byte Prop => ref MakeRef<Byte>(123);
[Networked] public Byte* Prop => MakePtr<Byte>(123);
```


## Change Detection

See [Change Detection](change-detection.md)

## Advanced Bool Handling

In game networking, it is often recommended to use an int instead of bool for use cases where a change of the value might go undetected (for example the bool flipped to true and then back to false before serialization, or the toggle was lost due to culling, data loss, shared mode squashing, player joining late etc).

One strategy for this is to use an int sign value to encode the bool state, and use the absolute value to store additional information such as how many times the value has changed, or when the value was last changed.

```csharp
public class MyNetworkBehaviour : NetworkBehaviour
{
  // This is the backing value for our virtual bool.
  [Networked] int _intToggle { get; set; }
  
    
  // This property will automatically encode the change count into the backing value,
  // while still acting like a normal bool.
  private bool CountToggle 
  {
    // This assumes 0 to mean false, <= can be used to make 0 indicate true.
    get => _intToggle > 0;
    // Every call to set increments the absolute value
    // and sets the sign to negative for false, positive for true.
    set =>
      _intToggle = _intToggle >= 0 ? 
        value ?   _intToggle + 1 : -(_intToggle + 1) :
        value ? -(_intToggle - 1):   _intToggle - 1;
  }

  private int toggleCount => _intToggle >= 0 ? _intToggle : -_intToggle;
}
```

```csharp
public class MyNetworkBehaviour : NetworkBehaviour
{
  // This is the backing value for our virtual bool.
  [Networked] int _intToggle { get; set; }

  // This property will automatically encode the current tick into the backing value,
  // while still acting like a normal bool.
  private bool TickToggle 
  {
    get => _intToggle > 0;
    set => _intToggle = value ? Runner.Tick : -Runner.Tick;
  }

  private Tick toggleLastChangedTick => _intToggle >= 0 ? _intToggle : -_intToggle;

}
```


## Interpolation

See [Snapshots and Interpolation](../advanced/network-buffers.md#snapshots_and_interpolation)


## Generics

It is possible to create templated classes deriving from `NetworkBehaviour`. These can even contain `[Networked]` properties.

```csharp
// This is VALID
class ValidGenericClass_With_NonGenericProperty<T> : NetworkBehaviour {
    [Networked] public int Prop { get; set; }
}
```

However, it is __NOT__ possible to have a _generic_ `[Networked]` property of type &lt;T&gt;.

```csharp
// This is INVALID
class InValidGenericClass_With_GenericProperty<T> : NetworkBehaviour {
    [Networked] public T Prop { get; set; }
}
```
