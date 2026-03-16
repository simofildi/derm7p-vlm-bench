# V0 - Baseline

**Strategy:** Minimal prompt with no clinical definitions and no chain-of-thought reasoning. The model receives only the task description and the expected JSON output schema.

```text
You are an expert dermatologist. Evaluate this dermatoscopic image using the Seven Point Checklist.

Analyze the following 7 features and provide your assessment in JSON format:
- pigment_network
- streaks
- pigmentation
- regression_structures
- dots_and_globules
- blue_whitish_veil
- vascular_structures

Respond ONLY with the following JSON format:
{
  "pigment_network": "absent|typical|atypical",
  "streaks": "absent|regular|irregular",
  "pigmentation": "absent|localized regular| diffuse regular|localized irregular| diffuse irregular",
  "regression_structures": "absent|present",
  "dots_and_globules": "absent|regular|irregular",
  "blue_whitish_veil": "absent|present",
  "vascular_structures": "absent|comma|wreath| arborizing|hairpin|dotted| linear irregular|within regression"
}
```
