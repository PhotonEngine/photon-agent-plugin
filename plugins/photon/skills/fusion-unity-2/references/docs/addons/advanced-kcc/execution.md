---
title: Execution
url: https://doc.photonengine.com/fusion/v2/addons/advanced-kcc/execution
product: fusion
version: v2
language: en-us
description: "Following diagram shows the default execution order of Fusion callbacks used by KCC within a single Unity frame. Following scenarios are possible:"
timestamp: 2026-07-16
---

# Execution

## Default execution

Following diagram shows the default execution order of Fusion callbacks used by KCC within a single Unity frame.

![KCC execution flow.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/kcc-execution-flow.jpg)

*KCC execution flow.*

- (1) is executed only when new data from the server is received.
- (2) is executed when simulating `1-N` forward ticks.
- (3) is executed if there is no enough delta time to simulate new tick.
- (4) is executed if there are more resimulation or forward ticks pending simulation.
- (5) is executed after all resimulation and forward ticks are simulated.

Following scenarios are possible:

1. New data received from the server = [Y] resimulation ticks => [X] forward ticks => render update.
2. No data received = [X] forward ticks => render update.
3. No data received and no enough delta time = Only render update.

Following diagrams show a detailed overview of Fusion callbacks followed by execution of KCC internal logic.

![Detailed overview of KCC execution.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/kcc-detailed-execution.jpg)

*Detailed overview of KCC execution.*

⚠️ Some operations are valid only for input/state authority or proxy. For example proxy never writes to the network buffer.

Execution of `Move` subroutines is defined by `Input Authority Behavior` and `State Authority Behavior` in [KCC Settings](data-layer.md#kcc_settings) section.

<table class="table">
<thead>
    <tr>
        <th>
            Input Authority Behavior
        </th>
        <th>
            Fixed Update
        </th>
        <th>
            Render Update
        </th>
    </tr>
</thead>
<tbody>
    <tr>
        <th>
            Predict Fixed | Interpolate Render
        </th>
        <td>
            Move (Predicted)
        </td>
        <td>
            Move (Interpolated)
        </td>
    </tr>
    <tr>
        <th>
            Predict Fixed | Predict Render
        </th>
        <td>
            Move (Predicted)
        </td>
        <td>
            Move (Predicted)
        </td>
    </tr>
</tbody>
</table>


<table class="table">
<thead>
    <tr>
        <th>
            State Authority Behavior
        </th>
        <th>
            Fixed Update
        </th>
        <th>
            Render Update
        </th>
    </tr>
</thead>
<tbody>
    <tr>
        <th>
            Predict Fixed | Interpolate Render
        </th>
        <td>
            Move (Predicted)
        </td>
        <td>
            Move (Interpolated)
        </td>
    </tr>
    <tr>
        <th>
            Predict Fixed | Predict Render
        </th>
        <td>
            Move (Predicted)
        </td>
        <td>
            Move (Predicted)
        </td>
    </tr>
</tbody>
</table>


## Manual execution

By default KCC fixed/render updates execute before `HitboxManager` to support lag compensation.

For precise execution order control, manual execution can be enabled:

```csharp
public class Player : NetworkBehaviour
{
    public KCC KCC;

    public override void Spawned()
    {
        KCC.SetManualUpdate(true);
    }

    public override void FixedUpdateNetwork()
    {
        KCC.ManualFixedUpdate();
    }

    public override void Render()
    {
        KCC.ManualRenderUpdate();
    }
}
```
