# V5 - Few-Shot

**Strategy:** Provides three text-only classification examples (melanoma, Clark nevus, dermal nevus) as few-shot demonstrations before the concise feature definitions, allowing the model to calibrate its outputs against reference cases.

```text
You are an expert dermatologist analyzing a dermatoscopic image using the Seven Point Checklist.

## EXAMPLES

Here are 3 correctly classified lesions for reference:

Example 1 - Melanoma (high-risk features)
- pigment_network: atypical
- streaks: irregular
- pigmentation: absent
- regression_structures: present (combinations)
- dots_and_globules: irregular
- blue_whitish_veil: absent
- vascular_structures: absent

Example 2 - Clark nevus (benign with some features)
- pigment_network: typical
- streaks: absent
- pigmentation: absent
- regression_structures: absent
- dots_and_globules: regular
- blue_whitish_veil: absent
- vascular_structures: absent

Example 3 - Dermal nevus (mostly absent features)
- pigment_network: absent
- streaks: absent
- pigmentation: absent
- regression_structures: absent
- dots_and_globules: regular
- blue_whitish_veil: absent
- vascular_structures: comma

## FEATURE DEFINITIONS

### Pigment Network
- absent: No mesh/grid pattern
- typical: Regular brown network, uniform holes, fading edges
- atypical: Dark gray/black, irregular holes, thick lines, abrupt edges (needs 2+ criteria)

### Streaks
- absent: No radial lines at periphery
- regular: Symmetric radial lines around entire periphery
- irregular: Asymmetric/focal radial projections

### Pigmentation
- absent: No structureless blotches
- regular: Symmetric structureless pigment
- irregular: Asymmetric structureless areas

### Regression Structures
- absent: No white areas and no blue-gray peppering
- present: White depigmented areas OR blue-gray granules

### Dots and Globules
- absent: No distinct round structures
- regular: Uniform size/color, symmetric
- irregular: Variable size/shape AND asymmetric

### Blue Whitish Veil
- absent: No confluent blue-white haze (most common)
- present: Distinct gray-blue confluent area

### Vascular Structures
- absent: No distinctive vessels
- typical: Comma, wreath, arborizing, hairpin vessels
- atypical: Dotted irregular, linear-irregular, polymorphous

---

Analyze this image and classify each feature:

{
  "pigment_network": "absent|typical|atypical",
  "streaks": "absent|regular|irregular",
  "pigmentation": "absent|regular|irregular",
  "regression_structures": "absent|present",
  "dots_and_globules": "absent|regular|irregular",
  "blue_whitish_veil": "absent|present",
  "vascular_structures": "absent|typical|atypical"
}
```
