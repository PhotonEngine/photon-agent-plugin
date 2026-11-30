---
title: INetworkStruct
url: https://doc.photonengine.com/fusion/v2/manual/fusion-types/inetworkstruct
product: fusion
version: v2
language: en-us
description: "Define custom networked value types in Fusion 2 with INetworkStruct: blittable structs you can use in [Networked] properties, RPCs, and network collections."
timestamp: 2026-07-21
---

# INetworkStruct

## Overview

`INetworkStruct` defines a struct which can be used by Fusion for [Networked Properties](../network-behaviour.md#networked_properties) and [RPC](../data-transfer/rpcs.md) methods.

A user-defined `INetworkStruct` must:

- be a struct type
- implement the `INetworkStruct` interface
- be [blittable](https://learn.microsoft.com/en-us/dotnet/framework/interop/blittable-and-non-blittable-types)

These structs can also be nested as fields inside other `INetworkStructs`.

#### Blittable Requirement

A `INetworkStruct` must be blittable, which means it has an absolute memory footprint in both managed and unmanaged contexts. As such, **field** members may **NOT** be:

- any ref types
- a `string` or `char` (use `NetworkString` instead)
- a `bool`  (use `NetworkBool` or an int instead).

NOTE: Bools will compile and may work for most use cases, but they are not guaranteed to work across platforms - so we recommend NetworkBool in their place.

[Learn more about .Net blittable types](https://learn.microsoft.com/en-us/dotnet/framework/interop/blittable-and-non-blittable-types)

### Allowed Field Types

Field members directly affect the memory footprint and alignment of a struct, and therefore MUST be blittable types. Property members which are not auto-implementing and method members do not affect the memory layout, and therefore are not restricted to these types. The following table lists safe field types that can be included in an `INetworkStruct`:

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
            <td><a href="network-collections.md#networkarrayt">NetworkArray&lt;T&gt;</code></a> with a maximum <code>Length</code> set using the <code>[Capacity]</code> attribute (defaults to 1)</td>
            <td><a href="network-collections.md#networkdictionaryk-v">NetworkDictionary&lt;K, V&gt;</a> with a maximum <code>Count</code> set using the <code>[Capacity]</code></td>
            <td><a href="network-collections.md#networklinkedlistt">NetworkLinkedList&lt;T&gt;</a> with a maximum <code>Count</code> set using the <code>Capacity</code> attribute</td>
            <td colspan="2"><a href="network-collections.md#networkstringsize">NetworkString&lt;_size&gt;</a> with a maximum <code>Size</code> set using the any of the predefined <code>IFixedStorage</code> types, which are named <code>_X</code>, where X is the size of storage struct <code>_32</code> for example</td>
        </tr>
        <tr>
            <th class="table table-centered crossheading" colspan="5">Fixed-Size Buffers</th>
        </tr>
        <tr>
            <td class="table table-centered crossheading" colspan="5"><b><i>unsafe</i></b>: such as <code>fixed int MyArray[32]</code></td>
        </tr>
    </tbody>
</table>    


## Usage

### INetworkStruct as Networked Properties

Note that structs are [value types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types). For convenience Networked Properties can use the `ref` keyword. This allows for direct modification of the properties members without needing to work with copies.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct NetworkStructExample : INetworkStruct
  {
    public int IntField;
  }

  // For convenience, declared Networked INetworkStructs can use the ref keyword,
  // which allows direct modification of members without needing to work with copies.
  [Networked]
  public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

  // You can also declare Networked structs normally,
  // but be aware the getter will return a copy and not a reference.
  [Networked]
  public NetworkStructExample NetworkedStruct { get; set; }

  public override void Spawned()
  {
    NetworkedStruct.IntField = 5;
    Debug.Log(NetworkedStruct.IntField); // prints default value (0) and not 5.

    NetworkedStructRef.IntField = 5;
    Debug.Log(NetworkedStructRef.IntField); // prints 5
  }
}
```

### Simple Blittable Value Types

Primitives and blittable structs can just be declared as basic fields. No extra coding or attributes are required.

```csharp
using Fusion;
using UnityEngine;


public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct NetworkStructExample : INetworkStruct
  {
    // Primitives, blittable structs and Enum types, can be used normally as a field.
    // Except bools, which are non-blittable and cannot be used as fields.
    public SnapAxis   EnumField;
    public int        IntField;
    public float      FloatField;
    public Color32    Color32Field;
    public Vector2Int VectorIntField;
    public Vector3    VectorField;

    // for additional compression Fusion's compressed structs can be used
    public FloatCompressed    CompressedFloatField;
    public Vector3Compressed  CompresssedVectorField;
  }
```

### Bools

Bools are non-blittable, therefore the `bool` type **cannot** be safely used for fields. Fusion provides a `NetworkBool` type which can be used interchangeably with `bool`, which requires less code to implement than a `bool` property, and is blittable.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct NetworkStructExample : INetworkStruct
  {
    // The preferred way to network a boolean is to use the NetworkBool type.
    public NetworkBool NetworkBool;

    // [Networked] is required for the primitive bool in order to instruct
    // the ILWeaver to create the required backing int and implementation.
    // Note that we do NOT declare this as an auto-implemented property,
    // but instead with an empty getter/setter.
    [Networked]
    public bool PrimitiveBool { get => default; set { } }
 }
```

The `bool`type  may be used for properties as long as they are NOT auto-implementing.

### Strings

String and Char types are non-blittable, so the `string` type may not be used safely for fields, but may be used for non-auto-implementing properties.

Fusion provides a [`NetworkString<_size>`](network-collections.md#networkstring_lt_size_) type which can be used interchangeably with `string`, which produces fewer allocations, is more performant, and requires less code to implement than a `string` property.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct NetworkStructExample : INetworkStruct
  {
    // The easiest and cleanest way to use a string in an INetworkStruct
    // is to use the Fusion NetworkString<> type as a field.
    // _16 here indicates that we are allocating a capacity of 16 characters.
    public NetworkString<_16> Name;

    // Optionally a regular string can be used as a Property (not a field)
    [Networked]       // Notifies the ILWeaver to extend this property
    [Capacity(16)]    // allocates memory for 16 characters
    [UnityMultiline]  // Optional attribute to force multi-line in inspector.
    public string StringProperty { get => default; set { } }
  }

  // For convenience, declared Networked INetworkStructs can use the ref keyword,
  // which allows direct modification of members without needing to deal with copies.
  [Networked]
  public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

  public override void Spawned()
  {
    NetworkedStructRef.Name = "John Conner";
  }
}
```

### Network Collections

For details on using Network Collections, refer to the [Network Collections](network-collections.md) page.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct  NetworkStructExample : INetworkStruct
  {
    // Network Collections must be NOT be declared as auto-implemented properties,
    // and with only a default getter (the IL Weaver will replace the getter).
    [Networked, Capacity(16)]
    public NetworkDictionary<int, NetworkString<_4>> DictOfStrings => default;
  }

  // For convenience, declared Networked INetworkStructs can use the ref keyword,
  // which allows direct modification of members without needing to work with copies.
  [Networked]
  public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

  public override void Spawned()
  {
    NetworkedStructRef.DictOfStrings.Set(1, "One");
    NetworkedStructRef.DictOfStrings.Set(4, "Four");

    Debug.Log($"Values Set: " +
              $"1:{NetworkedStructRef.DictOfStrings.Get(1)} " +
              $"4:{NetworkedStructRef.DictOfStrings[4]}");
  }
}
```

### Fusion Object and ID Types

While an `INetworkStruct` cannot resolve Fusion objects by their Id (it is unaware of the associated NetworkRunner), it can still store those Ids. Finding references must be done in the NetworkBehaviour, as the NetworkRunner instance is required to resolve these lookups.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct NetworkStructExample : INetworkStruct
  {
    // Fusion Object and Ref ID types are backed by integers,
    // so they are blittable and can be used as basic fields.
    public NetworkId          NetworkIdField;
    public NetworkBehaviourId NetworkBehaviourIdField;
    public PlayerRef          PlayerRefField;
  }

  [Networked]
  public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();


  public override void Spawned()
  {
    // Capture this NetworkBehaviour's Id.
    NetworkedStructRef.NetworkBehaviourIdField = this;
  }

  public override unsafe void FixedUpdateNetwork()
  {
    // Look up the NetworkObject on the Runner using the networked ID.
    Runner.TryFindBehaviour(NetworkedStructRef.NetworkBehaviourIdField, out var nb);
    Debug.LogWarning($"NBID: {(nb == null ? "Null NB" : nb.Id.ToString())}");
  }
}
```

### INetworkStruct Nesting

Since structs which implement `INetworkStruct` are blittable, they can be used as fields inside other `INetworkStruct` definitions.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{
  public struct InnerStruct : INetworkStruct
  {
    public int IntField;
  }

  public struct OuterStruct: INetworkStruct
  {
    public InnerStruct Inner;
  }

  [Networked]
  public ref OuterStruct Outer => ref MakeRef<OuterStruct>();
}
```

### OnChanged with Nested INetworkStructs

The `OnChanged` callback for nested `INetworkStructs` detects changes in any change the the entire struct, and individual values cannot be monitored for changes. If you need a callback for individual fields/properties, keep that variable in the `NetworkBehaviour` as its own Networked Property.

```csharp
using Fusion;
using UnityEngine;

public class NetworkStructSampleCode : NetworkBehaviour
{

  public struct NetworkStructExample : INetworkStruct
  {
    public NetworkBool NetworkBool;
  }

  [Networked(OnChanged = nameof(OnNetworkStructChanged))]
  public ref NetworkStructExample NetworkedStructRef => ref MakeRef<NetworkStructExample>();

  // Note that OnChanged monitors any changes to the ENTIRE INetworkStruct,
  // so this callback will be triggered by ANY changes to the struct.
  public static void OnNetworkStructChanged(Changed<NetworkStructSampleCode> changed)
  {
    Debug.LogWarning($"Bool changed {changed.Behaviour.NetworkedStructRef.NetworkBool}");
  }

  public override unsafe void FixedUpdateNetwork()
  {
    // Toggle the nested bool value every tick, to trigger the OnChanged callback.
    NetworkedStructRef.PrimitiveBool = !NetworkedStructRef.NetworkBool;
  }
}
```

### Fixed-Size Buffers (Unsafe)

Unsafe fixed-size buffers are valid, as they have a strictly defined memory footprint and alignment.

```csharp
public struct NetworkStructExample : INetworkStruct
{
  // Fixed is allowed, and can be used for advanced custom unsafe handling.
  public unsafe fixed byte FixedArray[32];
}
```
