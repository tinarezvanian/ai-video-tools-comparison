# Standard Test Prompts for AI Video Tool Evaluation

These are the prompts used to evaluate each tool in the comparison. They are designed to specifically test the capabilities most relevant to architectural and product visualization use cases.

## Category A: Identity Preservation

These test whether a tool can maintain the same subject across multiple generations or frames.

### A1: Same Vanity, Different Angle
> "Smoky walnut bathroom vanity with grigio armani marble top, brushed nickel hardware, floating wall mount, photographed from a three-quarter left angle, warm natural light from window, architectural photography, 8K"

Then immediately:

> "Same vanity, photographed from the front, identical materials and lighting"

**Pass criteria:** The two outputs must show recognizably the same vanity — same wood grain pattern, same stone veining, same proportions.

### A2: Material Lock Across Lighting Changes
> "Calacatta Gold marble countertop, photographed in warm morning light"

Then:

> "Same Calacatta Gold marble countertop, photographed in cool evening light"

**Pass criteria:** Lighting changes; stone pattern, veining, and color baseline remain consistent.

## Category B: Geometric Accuracy

These test whether the tool respects specified dimensions and configurations.

### B1: Specific Width
> "60-inch wide double-sink bathroom vanity, two equal-width drawers under each sink, floating wall mount"

**Pass criteria:** Output shows two clearly-defined sink areas, two visible drawer fronts of equal width, and the vanity reads as appropriately wide.

### B2: Module Layout
> "Bathroom vanity with three storage modules: left side has two drawers, center has open shelf, right side has cabinet doors"

**Pass criteria:** All three module types are visible and in the correct positions.

## Category C: Camera Motion (video-only)

These test the quality of video-specific capabilities.

### C1: Slow Pan
> "Slow horizontal pan from left to right across a luxury bathroom vanity, revealing the full surface"
> Duration: 8 seconds

**Pass criteria:** Smooth motion, no jitter, materials remain consistent, no morphing of fixed elements.

### C2: Tilt to Surface
> "Camera starts wide on a bathroom vanity, then tilts down to reveal stone surface detail"
> Duration: 6 seconds

**Pass criteria:** Smooth tilt motion, surface detail is visible and sharp at the end of the clip.

### C3: Pull-Back Reveal
> "Camera starts close on the marble surface texture, then pulls back to reveal the entire vanity in its bathroom context"
> Duration: 10 seconds

**Pass criteria:** Smooth pull-back, no warping, final frame shows believable architectural context.

## Category D: Material Realism

### D1: Stone Veining
> "Close-up of Carrara marble surface, showing natural veining patterns and slight warm undertones"

**Pass criteria:** Veining patterns look organic, not procedural or repetitive. Colors are accurate.

### D2: Wood Grain
> "Smoky walnut wood cabinet door, close-up, showing natural grain pattern and matte finish"

**Pass criteria:** Grain appears natural, finish is correctly matte (not glossy or plastic-looking).

### D3: Brushed Metal
> "Brushed nickel faucet, close-up showing surface texture and warm reflections"

**Pass criteria:** Brushed texture is visible, reflections are subtle (not chrome-mirror).

## Category E: Brand Consistency

### E1: Style Reference
With reference images of three Root Studio vanities provided:
> "A new vanity in the same style as the references, but with a different stone selection"

**Pass criteria:** The output should clearly belong to the same brand family — similar proportions, hardware language, and material vocabulary.

## Scoring Methodology

Each tool is scored 0–5 on:
1. **Quality** — overall visual fidelity
2. **Controllability** — adherence to prompt specifics
3. **Consistency** — identity preservation across related generations
4. **Speed** — wall-clock time per generation

Composite score is the average.

For each category, three independent generations are produced and the median result is recorded.

---

*This methodology is open-source. If you're benchmarking AI video tools on similar use cases, feel free to adopt or adapt it.*
