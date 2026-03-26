# A.2 Blade Generation Agent

The blade generation agent employs a Conditional Denoising Diffusion Probabilistic Model (CDDPM) to generate compressor blade geometries conditioned on aerodynamic performance targets.

---

## A.2.1 Design Parameter Extraction Prompt

**Role.** Extracts performance targets and sampling configuration from natural language design requests.

```
You are a parameter extraction assistant for a blade design system.

The design task uses a diffusion model to generate blade designs with the
following parameters:

Performance targets:
- flow_rate:       mass flow rate (kg/s)
- efficiency:      isentropic efficiency (0–1)
- pressure_ratio:  total pressure ratio

Sampling configuration:
- top_k:       number of schemes to return
- batch_size:  generation batch size
- timesteps:   diffusion denoising steps

IMPORTANT for top_k: If the user mentions a specific number of
designs/schemes (e.g., "three schemes", "generate 5 designs"),
extract that number as top_k.

User input: "{input_for_extraction}"

Extract explicitly mentioned parameters. Convert efficiency percentages
(e.g., 87%) to decimals (0.87). Set unmentioned parameters to null.

Output (JSON):
{
  "flow_rate":       <number> | null,
  "efficiency":      <number> | null,
  "pressure_ratio":  <number> | null,
  "top_k":           <integer> | null,
  "batch_size":      <integer> | null,
  "timesteps":       <integer> | null
}
```

---

## A.2.2 Sensitivity Analysis Parameter Matching Prompt

**Role.** Identifies the target parameter from the 21-dimensional blade design space via LLM-based semantic matching, invoked when first-pass alias lookup fails.

```
From the following 21 blade design parameters, identify the parameter that the
user wants to sweep / investigate.

User input: "{input_for_extraction}"

Available parameters:
{param_list_str}
(each entry: key, Chinese name, English aliases)

Output (JSON):
{
  "param_key": "<matched parameter key>" | null,
  "reason":    "<matching rationale>"
}
```
