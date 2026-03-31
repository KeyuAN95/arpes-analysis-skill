# ARPES Data Analysis Skill Design

**Date:** 2026-03-31  
**Skill Name:** analyzing-arpes-data  
**Type:** Pattern + Reference Hybrid  

## Overview

This skill provides structured guidance for analyzing Angle-Resolved Photoemission Spectroscopy (ARPES) data using Python. It follows an interactive notebook-style workflow where visualization guides calibration decisions. The skill emphasizes publication-quality output with proper physical units.

**Core Principle:** ARPES analysis is a visual feedback loop—always inspect data before and after each calibration step.

---

## Skill Structure

```
skills/
  analyzing-arpes-data/
    SKILL.md              # Main reference (this design)
```

### Frontmatter

```yaml
---
name: analyzing-arpes-data
description: Use when working with ARPES data in Python, importing NeXus/HDF5 files, calibrating Fermi energy or momentum, extracting EDCs/MDCs, or preparing publication-quality figures with proper physical units
---
```

---

## Content Sections

### 1. Overview (1-2 sentences)
Brief explanation of what ARPES data analysis entails and why this skill exists.

### 2. When to Use

**Use when:**
- Loading ARPES data from NeXus (.nxs) or HDF5 files
- Calibrating Fermi energy using edge fitting or gold reference
- Calibrating momentum via symmetrization or angle-to-k conversion  
- Extracting Energy Distribution Curves (EDCs) or Momentum Distribution Curves (MDCs)
- Creating publication-ready figures with proper axis labels and physical units
- Visualizing dispersion relations and band structure

**When NOT to use:**
- Raw data processing (detector calibration, beamline-specific corrections)
- Advanced fitting (self-energy analysis, many-body calculations)
- Data acquisition or experimental setup

### 3. Core Pattern: The ARPES Analysis Loop

**Visual Workflow:**
```dot
digraph arpes_loop {
    "Load Data" -> "Visualize Raw" -> "Calibrate Energy" -> "Calibrate Momentum" -> "Extract Curves" -> "Export Figure";
    "Calibrate Energy" -> "Visualize Raw" [label="iterate", style=dashed];
    "Calibrate Momentum" -> "Calibrate Energy" [label="refine", style=dashed];
    "Extract Curves" -> "Calibrate Momentum" [label="verify", style=dashed];
}
```

**Key Principles:**
1. Always visualize before and after calibration
2. Iteration is normal—dashed lines show refinement loops
3. Verify each step before proceeding to the next

### 4. Quick Reference Table

| Operation | pyarpes Code | Notes |
|-----------|--------------|-------|
| **Load NeXus** | `arpes.io.load_data('file.nxs')` | Returns xarray Dataset |
| **Load HDF5** | `arpes.io.load_data('file.h5')` | Auto-detects format |
| **Plot dispersion** | `data.S.plot()` | S = intensity dataarray |
| **Fermi edge fit** | `arpes.fits.fit_fermi_edge(data)` | Returns E_F shift |
| **Shift energy** | `data.shift_coords(eV=shift)` | Calibrate to E_F |
| **Angle to k** | `data.kspace.convert()` | Converts to momentum |
| **Extract EDC** | `data.sel(kx=0, method='nearest')` | Fixed k, vary E |
| **Extract MDC** | `data.sel(eV=0, method='nearest')` | Fixed E, vary k |
| **Symmetrize** | `data.symmetrize(axis='kx')` | Mirror symmetry |
| **Smooth** | `data.gaussian_filter(sigma=0.5)` | Reduce noise |

### 5. Calibration Methods

**5.1 Fermi Edge Fitting**
```python
from arpes.fits import fit_fermi_edge
result = fit_fermi_edge(data.sel(eV=slice(-0.1, 0.1)))
ef_shift = result.params['ef'].value
data_calibrated = data.shift_coords(eV=-ef_shift)
```

**5.2 Gold Reference**
```python
gold_ref = arpes.io.load_data('gold.nxs')
ef_shift = find_energy_offset(gold_ref, data)
data_calibrated = data.shift_coords(eV=-ef_shift)
```

**5.3 Symmetrization (Momentum)**
```python
# Auto-symmetrize
data_sym = data.symmetrize(axis='kx')

# Manual mirror
data_flipped = data.assign_coords(kx=-data.kx)
```

### 6. Publication Standards

**Required on ALL figures:**
- **Energy axis:** "Binding Energy (eV)" or "E - E_F (eV)"
- **Momentum axis:** "k_x (Å⁻¹)" or "k_∥ (Å⁻¹)"
- **Colorbar:** "Intensity (arb. units)" or normalized units
- **Font size:** ≥ 12 pt for axis labels, ≥ 10 pt for ticks

**Export settings:**
```python
plt.savefig('figure.pdf', dpi=300, bbox_inches='tight')
plt.savefig('figure.png', dpi=600, bbox_inches='tight')
```

### 7. Common Mistakes

| Mistake | Why It Happens | Fix |
|---------|----------------|-----|
| **Missing energy units** | Forgot to label after calibration | Always use `plt.xlabel('Binding Energy (eV)')` |
| **Wrong momentum coords** | Confused angle vs k-space | Check if data converted: `data.kspace` |
| **Noisy EDCs/MDCs** | Extracted from raw data | Apply smoothing first: `.gaussian_filter()` |
| **Wrong Fermi level** | Fitted too far from edge | Use data within ±100 meV of edge |
| **Inverted color scale** | Default 'viridis' misleading | Use 'hot' or 'Blues' for intensity |
| **Low-res figures** | Default DPI too low for pubs | Always specify `dpi=300` minimum |

### 8. Complete Example

```python
import arpes
import matplotlib.pyplot as plt

# 1. LOAD
data = arpes.io.load_data('022_TiSe2.nxs')

# 2. VISUALIZE RAW
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
data.S.plot(ax=axes[0])
axes[0].set_title('Raw Data')

# 3. CALIBRATE ENERGY (Fermi edge fit)
from arpes.fits import fit_fermi_edge
ef_result = fit_fermi_edge(data.sel(eV=slice(-0.1, 0.1)))
ef_shift = ef_result.params['ef'].value
data = data.shift_coords(eV=-ef_shift)

# 4. CALIBRATE MOMENTUM
data = data.kspace.convert()

# 5. VISUALIZE CALIBRATED
data.S.plot(ax=axes[1])
axes[1].set_title('Calibrated')
axes[1].set_xlabel('k_x (Å⁻¹)')
axes[1].set_ylabel('E - E_F (eV)')

# 6. EXTRACT EDC
edc = data.sel(kx=0, method='nearest')
fig2, ax2 = plt.subplots()
edc.S.plot(ax=ax2)
ax2.set_xlabel('E - E_F (eV)')
ax2.set_ylabel('Intensity (arb. units)')

# 7. EXPORT
plt.savefig('TiSe2_analysis.pdf', dpi=300, bbox_inches='tight')
```

---

## Implementation Notes

### Target Word Count: <500 words
- Overview: 2 sentences
- When to Use: Bullet list
- Core Pattern: Flowchart + 3 principles
- Quick Reference: Table only
- Calibration: Code blocks only
- Publication Standards: Bullet list
- Common Mistakes: Table
- Example: Single complete script

### CSO Keywords
- ARPES, angle-resolved photoemission
- NeXus, HDF5, .nxs
- Fermi energy, E_F, binding energy
- Momentum, k-space, angle-to-k
- EDC, MDC, dispersion
- pyarpes, xarray
- Publication, units, eV, Å⁻¹

### Testing Approach
This is a **technique skill** (how-to guide). Test with:
1. Application scenarios: Can agent apply calibration methods correctly?
2. Variation scenarios: Can agent handle different file formats?
3. Publication check: Does agent include units on all outputs?

---

## Approval

**Design approved by:** [User]  
**Date:** 2026-03-31

---

## Next Steps

1. Write SKILL.md following this design
2. Test with subagent scenarios
3. Refine based on test results
4. Deploy to `~/.claude/skills/analyzing-arpes-data/`
