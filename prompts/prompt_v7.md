# V7 - Feature-by-Feature (Detailed)

**Strategy:** Same feature-by-feature approach as V6 (seven independent prompts per image, single-word answer) but with the rich clinical definitions from V1 for each feature.

### Pigment Network
```text
Analyze this dermatoscopic image for PIGMENT NETWORK.
Definition:
- absent: The lack of a reticular pattern or mesh-like structure within the lesion.
- typical: A light-to-dark-brown network with small, uniformly spaced network holes and thin network lines distributed more or less regularly throughout the lesion and usually thinning out at the periphery.
- atypical: A black, brown, or gray network with irregular holes and thick lines; often prominent, hyperpigmented, and ending abruptly at the periphery.
Based on these definitions, classify the pigment network in this image.
Answer with ONLY one word: absent, typical, or atypical
```

### Streaks
```text
Analyze this dermatoscopic image for STREAKS.
Definition:
- absent: No linear projections at the lesion periphery.
- regular: Symmetrical, radially arranged linear extensions (radial streaming) or bulbous projections (pseudopods) around the entire periphery (e.g., 'starburst' pattern of Spitz nevi).
- irregular: Focal, asymmetrical linear extensions or bulbous projections at the edge of the lesion; a specific sign of melanoma.
Based on these definitions, classify the streaks in this image.
Answer with ONLY one word: absent, regular, or irregular
```

### Pigmentation
```text
Analyze this dermatoscopic image for PIGMENTATION (structureless areas/blotches).
Definition:
- absent: No significant structureless areas of hyperpigmentation (blotches).
- regular: This includes:
  - localized regular: A clear, structureless area of pigment (blotch) that is centrally located or symmetrically distributed.
  - diffuse regular: Uniform structureless pigmentation distributed evenly throughout the entire lesion.
- irregular: This includes:
  - diffuse irregular: Structureless pigment areas (blotches) that are unevenly distributed, often obscuring underlying structures in an asymmetric or haphazard pattern.
  - localized irregular: Focal, eccentrically placed structureless pigment areas (blotches) that are asymmetric in distribution.
Based on these definitions, classify the pigmentation in this image.
Answer with ONLY one word: absent, regular, or irregular
```

### Regression Structures
```text
Analyze this dermatoscopic image for REGRESSION STRUCTURES.
Definition:
- absent: No signs of white scar-like areas or blue pepper-like granules.
- present: This includes:
  - white areas: White scar-like depigmentation (fibrosis) that is lighter than the surrounding skin, often irregular in shape.
  - blue areas: Multiple blue-gray dots ('peppering') or diffuse blue-gray areas (melanosis/ melanophages) irregularly distributed within the lesion.
  - combinations: The coexistence of both white scar-like depigmentation and blue-gray peppering/areas.
Based on these definitions, classify the regression structures in this image.
Answer with ONLY one word: absent or present
```

### Dots and Globules
```text
Analyze this dermatoscopic image for DOTS AND GLOBULES.
Definition:
- absent: No aggregated pigment clods or small distinct pigment structures.
- regular: Round to oval structures of similar size and color, distributed evenly (diffusely) or centrally within the lesion.
- irregular: Black, brown, or gray structures of variable size and shape, distributed asymmetrically or focally (often at the periphery).
Based on these definitions, classify the dots and globules in this image.
Answer with ONLY one word: absent, regular, or irregular
```

### Blue Whitish Veil
```text
Analyze this dermatoscopic image for BLUE WHITISH VEIL.
Definition:
- absent: No confluent blue-white pigmentation present.
- present: Irregular, confluent, gray-blue to whitish-blue diffuse pigmentation (often with a 'ground-glass' haze) that obscures underlying structures and is not associated with red-blue lacunes.
Based on these definitions, classify the blue whitish veil in this image.
Answer with ONLY one word: absent or present
```

### Vascular Structures
```text
Analyze this dermatoscopic image for VASCULAR STRUCTURES.
Definition:
- absent: No distinctive vascular structures visible.
- typical: This includes:
  - comma: Curved, slightly monomorphic vessels resembling a comma; typically associated with intradermal/compound nevi.
  - wreath: Vessels arranged in a radial wreath-like or crown-like pattern surrounding a central structure.
  - arborizing: Bright red, large-diameter branching vessels that taper into finer capillaries.
  - hairpin: U-shaped vessels (looped) often surrounded by a white halo.
- atypical: This includes:
  - dotted: Small, pin-point red dots (tips of capillary loops); irregular/polymorphous patterns.
  - linear, irregular: Vessels of varying shapes (linear, serpentine, corkscrew) and diameters, irregularly distributed.
  - within regression: Pink, indistinct, or linear vessels visible within white scar-like regression areas.
Based on these definitions, classify the vascular structures in this image.
Answer with ONLY one word: absent, typical, or atypical
```

