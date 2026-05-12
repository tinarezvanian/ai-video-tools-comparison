# Benchmark Methodology

How tools were evaluated for the comparison.

## Test Environment

- **Hardware:** MacBook Pro M1 Max (32GB RAM) for tools that run locally; cloud APIs otherwise
- **Test Period:** Q1–Q2 2025
- **Each tool tested at:** Highest quality tier available on standard subscription
- **Generations per prompt:** 3 (median result reported)

## What Was Measured

### 1. Quality (0–5)
Subjective rating of overall visual fidelity. Considers:
- Photorealism
- Material rendering accuracy
- Lighting believability
- Absence of common AI artifacts (deformed shapes, melting textures, etc.)

### 2. Controllability (0–5)
How well the tool followed prompt specifics:
- Adherence to specified dimensions
- Adherence to specified materials
- Adherence to specified camera motion (video)
- Adherence to specified lighting conditions

### 3. Consistency (0–5)
Across multiple generations of the same prompt, or across frames in a video:
- Material identity preservation
- Geometric stability
- Lighting baseline preservation

### 4. Speed (0–5)
Wall-clock time per generation, normalized:
- 5 = under 30 seconds
- 4 = 30–60 seconds
- 3 = 1–2 minutes
- 2 = 2–5 minutes
- 1 = 5+ minutes

### 5. Price
Reported as monthly subscription cost or per-generation cost. Not part of the composite score (price/value is highly use-case dependent).

## Test Prompt Set

Five categories of prompts (see `prompts/test_prompts.md`):

- **A.** Identity Preservation (2 prompts)
- **B.** Geometric Accuracy (2 prompts)
- **C.** Camera Motion (3 prompts, video only)
- **D.** Material Realism (3 prompts)
- **E.** Brand Consistency (1 prompt with references)

Total: 10–11 prompts per tool. Each generated 3 times. Median outputs scored.

## Limitations

This benchmark is honest about its scope:

1. **Single use case.** All prompts target architectural/interior visualization for a configurator product. A tool that scores poorly here might excel for other use cases (cinematic, character animation, etc.).
2. **Subjective scoring.** All quality and consistency ratings are subjective. They reflect a single practitioner's judgment for a specific production goal.
3. **Snapshot in time.** AI video tools improve rapidly. Scores reflect the state of each tool at the time of testing.
4. **No A/B blind testing.** The evaluator knew which tool produced each output. A future revision should incorporate blind comparison.

## Reproducibility

To reproduce this benchmark:

1. Use the prompts in `prompts/test_prompts.md` exactly as written
2. Test on the highest quality tier of each tool
3. Generate 3 outputs per prompt
4. Score the median output on each criterion
5. Submit results as a PR to add your data to `results/`

## Why This Methodology Matters

Existing AI video benchmarks tend to use:
- Generic prompts (a cat playing piano, a city at night)
- Aggregated subjective quality scores
- No specific use case framing

These benchmarks are useful for general capability comparison but useless for choosing a tool for a real production task. This methodology fills that gap by testing the specific capabilities that matter for one specific use case — and being completely transparent about what those are.
