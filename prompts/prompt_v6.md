# V6 - Feature-by-Feature (Concise)

**Strategy:** Instead of evaluating all seven features in a single prompt, seven independent prompts are issued per image---one for each criterion. Each prompt requests a single-word answer. Below we list all seven feature-specific prompts.

### Pigment Network
```text
Analyze this dermatoscopic image for PIGMENT NETWORK only.
Look for a mesh-like or reticular pattern of lines.
Classifications:
- absent: No network/mesh pattern visible
- typical: Regular brown network with uniform holes, thin lines, fading at edges
- atypical: Dark gray/black color, AND/OR irregular holes, AND/OR thick lines, AND/OR abrupt peripheral termination
Answer with ONLY one word: absent, typical, or atypical
```

### Streaks
```text
Analyze this dermatoscopic image for STREAKS only.
Look for linear projections at the lesion periphery (radial streaming or pseudopods).
Classifications:
- absent: No radial linear extensions at edges
- regular: Symmetric radial lines around the ENTIRE periphery (starburst pattern)
- irregular: Asymmetric, focal linear projections at edge
Answer with ONLY one word: absent, regular, or irregular
```

### Pigmentation
```text
Analyze this dermatoscopic image for PIGMENTATION (structureless areas/blotches) only.
Look for structureless hyperpigmented areas without any network or other pattern.
Classifications:
- absent: No structureless pigmented blotches
- regular: Structureless pigment that is centrally located OR symmetrically distributed
- irregular: Structureless pigment that is asymmetrically or eccentrically placed
Answer with ONLY one word: absent, regular, or irregular
```

### Regression Structures
```text
Analyze this dermatoscopic image for REGRESSION STRUCTURES only.
Look for white scar-like depigmented areas OR blue-gray peppering/granules.
Classifications:
- absent: No white areas AND no blue-gray peppering visible
- present: White depigmented areas OR distinct blue-gray granules are visible
Answer with ONLY one word: absent or present
```

### Dots and Globules
```text
Analyze this dermatoscopic image for DOTS AND GLOBULES only.
Look for small round or oval pigmented structures (distinct from network pattern).
Classifications:
- absent: No distinct dots or globules visible
- regular: Uniform dots/globules in size and color, evenly or centrally distributed
- irregular: Variable size/shape dots distributed asymmetrically, especially at periphery
Answer with ONLY one word: absent, regular, or irregular
```

### Blue Whitish Veil
```text
Analyze this dermatoscopic image for BLUE WHITISH VEIL only.
Look for a confluent blue-white hazy area that obscures underlying structures.
Classifications:
- absent: No confluent blue-white haze (most lesions lack this)
- present: Distinct gray-blue to whitish-blue confluent area visible
Answer with ONLY one word: absent or present
```

### Vascular Structures
```text
Analyze this dermatoscopic image for VASCULAR STRUCTURES only.
Look for visible blood vessels within the lesion.
Classifications:
- absent: No distinctive vessels visible
- typical: Comma, wreath, arborizing, or hairpin vessels
- atypical: Dotted irregular, linear-irregular, or polymorphous vessels
Answer with ONLY one word: absent, typical, or atypical
```

