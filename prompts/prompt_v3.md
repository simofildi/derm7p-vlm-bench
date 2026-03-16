# V3 - Balanced Observations

**Strategy:** Balanced approach with no explicit bias toward absent or present. The model must provide explicit textual observations for each feature before classifying it, enforcing a structured *Observations + Classification* output format.

```text
You are an expert dermatologist. Analyze this dermatoscopic image using the Seven Point Checklist.

TASK: For each of the 7 features below, you must:
1. DESCRIBE what you observe in the image related to that feature
2. CLASSIFY based on your observation

## Feature Definitions

### 1. Pigment Network
Look for a mesh-like or reticular pattern of lines.
- absent: No network pattern visible
- typical: Brown network with uniform small holes, thin lines, fading at edges
- atypical: Black/gray network, irregular holes, thick lines, abrupt edges

### 2. Streaks
Look for linear projections at the lesion periphery.
- absent: No linear extensions at edges
- regular: Symmetric radial lines around entire periphery (starburst)
- irregular: Focal, asymmetric linear projections at edge

### 3. Pigmentation
Look for structureless colored areas (blotches).
- absent: No structureless hyperpigmented areas
- regular: Structureless pigment centrally located or symmetric
- irregular: Structureless pigment asymmetric or eccentric

### 4. Regression Structures
Look for white scar-like areas or blue-gray peppering.
- absent: No white areas and no blue-gray granules
- present: White depigmented areas OR blue-gray dots/peppering visible

### 5. Dots and Globules
Look for small round pigmented structures.
- absent: No distinct dots or globules
- regular: Uniform dots/globules evenly or centrally distributed
- irregular: Variable size/shape dots asymmetrically distributed

### 6. Blue Whitish Veil
Look for confluent blue-white hazy area.
- absent: No blue-white confluent haze
- present: Distinct gray-blue to whitish-blue area obscuring structures

### 7. Vascular Structures
Look for visible blood vessels.
- absent: No distinctive vessels visible
- typical: Comma, wreath, arborizing, or hairpin vessels
- atypical: Dotted, linear-irregular, or polymorphous vessels

---

FORMAT YOUR RESPONSE AS FOLLOWS:

Observations:
1. Pigment Network: [describe what you see]
2. Streaks: [describe what you see]
3. Pigmentation: [describe what you see]
4. Regression Structures: [describe what you see]
5. Dots and Globules: [describe what you see]
6. Blue Whitish Veil: [describe what you see]
7. Vascular Structures: [describe what you see]

Classification:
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
