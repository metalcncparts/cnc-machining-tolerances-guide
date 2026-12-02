# CNC Machining Tolerances Explained: ISO 2768, GD&T Basics, and When ±0.005 mm Actually Matters

A tolerance is a promise about variation — and every promise has a price. Hold a dimension to ±0.1 mm and almost any CNC shop can make it quickly. Tighten the same dimension to ±0.005 mm and the job changes character: slower feeds, sharper tools, temperature-controlled inspection, and a much smaller margin for scrap. This guide explains where tight tolerances earn their cost, where they quietly waste it, and how to specify both on a drawing.

## What a tolerance really buys

Machining removes material with a rotating or sliding cutter, and the result is never the exact number in CAD. Tool deflection, spindle runout, fixture repeatability, material stress, and shop temperature all move the finished dimension by small amounts. A tolerance band is the range of movement you agree to accept.

Two consequences follow:

- **Tighter bands cost more.** The machinist must slow down, take lighter finishing passes, measure more often, and reject parts that drift. Inspection alone can double on a heavily toleranced part.
- **Tolerance should follow function.** A bore that seats a bearing needs control. A clearance hole that a bolt passes through does not. Good drawings are tight at interfaces and relaxed everywhere else.

## ISO 2768: the general tolerance safety net

Most drawings do not tolerance every dimension individually. Instead, a general tolerance standard covers the dimensions without explicit limits. The most common is **ISO 2768**, which defines four classes for linear dimensions:

| Class | Name | Example: 30–120 mm dimension |
|---|---|---|
| f | fine | ±0.15 mm |
| m | medium | ±0.3 mm |
| c | coarse | ±0.8 mm |
| v | very coarse | ±1.5 mm |

Class **m** is the usual default for machined parts. Class **f** should be a deliberate choice, not a habit: applying it across a whole drawing raises the cost of every feature, including the ones nobody measures. A common pattern is ISO 2768-m as the general block, with individual tight tolerances written only on the features that mate, seal, locate, or rotate.

## When ±0.005 mm is worth paying for

A ±0.005 mm tolerance (five microns either side) is precision territory. It is justified when the assembly can feel five microns:

- **Bearing seats and precision shafts**, where fit and preload depend on the exact diameter
- **Sealing faces**, where flatness and finish decide whether a gasket or O-ring holds pressure
- **Optical mounts and alignment interfaces**, where a few microns of tilt or offset move a beam or a sensor
- **Micro parts**, where the whole feature is only a few millimetres and five microns is a meaningful fraction of it

Outside those cases, ±0.005 mm usually buys inspection time, not performance. A housing wall, a clearance pocket, or a cosmetic face held to five microns will cost more and assemble exactly the same as one held to ±0.05 mm.

## GD&T basics: controlling what size cannot

Size tolerances describe how big a feature is. They do not describe how it behaves. Geometric dimensioning and tolerancing (GD&T) fills that gap:

- **Flatness** — how flat a surface must be, with no datum reference. Critical for sealing faces and mounting pads.
- **Perpendicularity** — how square a feature must be to a datum face or axis. Matters when a shaft or face must align with a mating part.
- **Runout** — how true a rotating surface runs relative to its axis. Controls wobble on shafts, pulleys, and spindles.
- **Position** — where a hole or feature must be located relative to datums, independent of its size. A hole can be perfectly round and still be in the wrong place; position tolerance is how you say so.

Used well, GD&T protects assembly function while letting size tolerances stay loose — often the cheapest combination on the drawing.

## Datums: measure from what the assembly uses

A datum is the reference surface or axis that other features are measured from. The strongest datum scheme mirrors assembly: the face the part seats on becomes the primary datum, and the bore or edge that locates it becomes secondary.

Weak datums create false failures. A datum taken from a small, deburred, or cosmetic edge makes inspection depend on a feature that does not control anything in the real assembly — good parts measure as bad, and the argument costs more than the machining. Choose datums that are large, stable, machined, and reachable by a probe or gauge, and give datum features their own form control.

## Material choice interacts with tolerance

Tolerance does not live apart from material. Two interactions catch engineers out:

- **Thermal expansion.** Aluminum expands roughly 23 µm per metre per °C; steel about 12 µm. A 200 mm aluminum part measured in a warm shop and inspected in a cool lab can honestly report different sizes. Precision work is measured at a stated temperature for this reason.
- **Machinability.** Free-machining alloys (6061-T6 aluminum, C360 brass) hold tight tolerances more easily than gummy or work-hardening ones. If a design needs both tight tolerance and an awkward material, expect the quote to reflect it.

If you are estimating part weight while choosing materials, our free [CNC feeds & speeds and tolerance calculator](https://metalcncparts.github.io/cnc-feeds-speeds-calculator/) includes a density-based weight estimator for common alloys.

## A short drawing checklist

Before sending a drawing for quotation:

1. General tolerance block stated (for example, ISO 2768-m), with tight tolerances only on functional features
2. Datums chosen from assembly surfaces, with form control on the datum features
3. Critical-to-function features flagged, with a sentence of assembly context
4. Material grade, temper, and stock form specified — "aluminum" alone is not a specification
5. Dimensions stated before or after finishing (anodize and plating change fit)
6. Model and drawing at the same revision, units unambiguous, quantity and reorder expectations mentioned

## About the author

This guide is maintained by Gazfull, a China-based precision CNC machining manufacturer. [Metal CNC Parts](https://www.metalcncparts.com/) produces custom parts to customer drawings — 3/5-axis milling, turning, mill-turn, Swiss turning, and Wire EDM — with tolerances to ±0.005 mm verified by CMM and optical measurement, no minimum order, and a free DFM review with every quote within 24 hours. Send a STEP file and drawing through [Metal CNC Parts](https://www.metalcncparts.com/) to get manufacturability feedback and pricing for your design.
