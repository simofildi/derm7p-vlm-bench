# V1 - Chain-of-Thought with Detailed Definitions

**Strategy:** Two-step prompt: the model first performs a detailed analysis using rich clinical definitions for each feature (Step~1), then outputs the structured JSON classification (Step~2). This encourages chain-of-thought reasoning.

```text
You are an expert dermatologist. Your task is to analyze this dermatoscopic image using the Seven Point Checklist.

STEP 1: DETAILED ANALYSIS
First, look at the image and describe what you see regarding the following 7 features. Use the definitions below to guide your analysis. Be descriptive and reason through your findings.

Definitions:
- Pigment Network:
  - absent: The lack of a reticular pattern or mesh-like structure within the lesion.
  - typical: A light-to-dark-brown network with small, uniformly spaced network holes and thin network lines distributed more or less regularly throughout the lesion and usually thinning out at the periphery.
  - atypical: A black, brown, or gray network with irregular holes and thick lines; often prominent, hyperpigmented, and ending abruptly at the periphery.

- Regression structures:
  - absent: No signs of white scar-like areas or blue pepper-like granules.
  - present:
    - white areas: White scar-like depigmentation (fibrosis) that is lighter than the surrounding skin, often irregular in shape.
    - blue areas: Multiple blue-gray dots ('peppering') or diffuse blue-gray areas (melanosis/melanophages) irregularly distributed within the lesion.
    - combinations: The coexistence of both white scar-like depigmentation and blue-gray peppering/areas, often indicating significant regression.

- Pigmentation:
  - absent: No significant structureless areas of hyperpigmentation (blotches).
  - localized regular: A clear, structureless area of pigment (blotch) that is centrally located or symmetrically distributed.
  - diffuse regular: Uniform structureless pigmentation distributed evenly throughout the entire lesion.
  - irregular:
    - diffuse irregular: Structureless pigment areas (blotches) that are unevenly distributed, often obscuring underlying structures in an asymmetric or haphazard pattern.
    - localized irregular: Focal, eccentrically placed structureless pigment areas (blotches) that are asymmetric in distribution.

- Blue Whitish Veil:
  - absent: No confluent blue-white pigmentation present.
  - present: Irregular, confluent, gray-blue to whitish-blue diffuse pigmentation (often with a 'ground-glass' haze) that obscures underlying structures and is not associated with red-blue lacunes.

- Vascular structures:
  - absent: No distinctive vascular structures visible.
  - comma: Curved, slightly monomorphic vessels resembling a comma; typically associated with intradermal/compound nevi.
  - wreath: Vessels arranged in a radial wreath-like or crown-like pattern surrounding a central structure (often a pore); typical of sebaceous hyperplasia.
  - arborizing: Bright red, large-diameter branching vessels that taper into finer capillaries; classic feature of basal cell carcinoma.
  - hairpin: U-shaped vessels (looped) often surrounded by a white halo; typically associated with seborrheic keratosis or keratinizing tumors.
  - atypical:
    - dotted: Small, pin-point red dots (tips of capillary loops); regular in Spitz nevi, but irregular/polymorphous in melanoma.
    - linear, irregular: Vessels of varying shapes (linear, serpentine, corkscrew) and diameters, irregularly distributed; highly specific for melanoma.
    - within regression: Pink, indistinct, or linear vessels visible within white scar-like regression areas.

- Streaks:
  - absent: No linear projections at the lesion periphery.
  - regular: Symmetrical, radially arranged linear extensions (radial streaming) or bulbous projections (pseudopods) around the entire periphery (e.g., 'starburst' pattern of Spitz nevi).
  - irregular: Focal, asymmetrical linear extensions or bulbous projections at the edge of the lesion; a specific sign of melanoma.

- Dots and Globules:
  - absent: No aggregated pigment clods or small distinct pigment structures.
  - regular: Round to oval structures of similar size and color, distributed evenly (diffusely) or centrally within the lesion.
  - irregular: Black, brown, or gray structures of variable size and shape, distributed asymmetrically or focally (often at the periphery).

STEP 2: CLASSIFICATION Based on your analysis above, output the final classification as a JSON object. IMPORTANT: The values must be one of the italicized terms from the definitions above. For nested definitions (like Vascular > atypical > dotted), you can output the leaf term (e.g. "dotted") or the category ("atypical").

{
  "pigment_network": "...",
  "streaks": "...",
  "pigmentation": "...",
  "regression_structures": "...",
  "dots_and_globules": "...",
  "blue_whitish_veil": "...",
  "vascular_structures": "..."
}
```
