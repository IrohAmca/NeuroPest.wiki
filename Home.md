![NeuroPest demo](images/demo.gif)

# NeuroPest Wiki

**NeuroPest** is a desktop fly pet whose behavior is not scripted: it is read out of a leaky integrate-and-fire (LIF) simulation of the fruit fly (*Drosophila melanogaster*) brain, built from the **FlyWire v783** connectome (138,639 neurons, 15.1 M synapses). Your mouse cursor, the screen content, food odor and hunger become spikes on real sensory neurons; what the fly does is decoded from real descending neurons.

> This wiki explains how the pieces fit together, the problems we ran into while building it, and the solutions we ended up with.
> Türkçe sürüm için kenar çubuğundaki **Türkçe** bölümüne ya da [Ana Sayfa](Ana-Sayfa) bağlantısına bakın.

## Start here

| Page | What it answers |
|---|---|
| [Architecture](Architecture) | Which processes and modules exist, and how a cursor movement becomes a wing beat |
| [Neural Layers](Neural-Layers) | The signal path: sensory input → projection neurons → connectome → descending neurons → behavior |
| [Reinforcement Learning](Reinforcement-Learning) | The Mushroom Body layer: dopamine as prediction error, valence, extinction, persistence |
| [Hunger and Metabolism](Hunger-and-Metabolism) | Energy budget, hunger gating, foraging and feeding |
| [Pheromone and Olfaction](Pheromone-and-Olfaction) | Invisible odor field and two-antenna steering (tropotaxis) |
| [Vision](Vision) | Compound-eye geometry, screen capture, looming and small-object detectors |
| [Problems and Solutions](Problems-and-Solutions) | What broke, why, and what fixed it |
| [Data and Attribution](Data-and-Attribution) | FlyWire license, citations, what is (not) in the repository |

## The idea in one picture

```mermaid
flowchart LR
    W[World<br/>cursor · screen pixels · food odor · walls] --> S[Sensory encoding<br/>Poisson spikes on<br/>real sensory neurons]
    H[Hunger] --> S
    S --> C[FlyWire LIF<br/>connectome<br/>15 k neuron tier]
    C --> D[Descending neurons<br/>GF · MDN · DNa02 · DNp09 · aDN]
    D --> B[Behavior state<br/>fly · retreat · freeze · groom · walk · stand]
    B --> F[Fly body<br/>position · heading · animation]
    F --> W
    M[Mushroom Body<br/>valence learning] <--> C
    M --> D
```

## Status

- Version at the time of writing: **v0.5.2** (see the [README](https://github.com/IrohAmca/NeuroPest#readme) for the current release).
- Windows is the primary target (screen capture uses GDI `BitBlt`).
- Code license: PolyForm Noncommercial 1.0.0. FlyWire data: CC BY-NC 4.0. See [Data and Attribution](Data-and-Attribution).

[Source code](https://github.com/IrohAmca/NeuroPest) · [Releases](https://github.com/IrohAmca/NeuroPest/releases) · [References](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md)
