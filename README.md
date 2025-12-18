# ℕᴿ Metric — Recursive Extended Natural Measurement

**A novel mathematical framework extending natural numbers with recursive depth.**

Authored by **Nicholas Reid Angell** | Boca Raton, FL | November 14, 2025

---

## 🎯 Overview

The **Recursive Extended Natural Measurement** (ℕᴿ) introduces a two-dimensional extension to natural numbers, pairing each natural number `n` with a positive real-valued "recursive depth" `r`. This framework enables sophisticated arithmetic operations and metric spaces that blend discrete and continuous mathematics.

## 📐 Mathematical Definition

```
ℕᴿ = {(n, r) | n ∈ ℕ, r ∈ ℝ⁺}
```

Where:
- `n` ∈ ℕ: A natural number (discrete component)
- `r` ∈ ℝ⁺: A positive real number representing recursive depth (continuous component)

### Core Operations

1. **Addition**: `(n₁, r₁) ⊕ (n₂, r₂) = (n₁ + n₂, merge(r₁, r₂))`
2. **Multiplication**: `(n₁, r₁) ⊗ (n₂, r₂) = (n₁ · n₂, merge(r₁, r₂))`
3. **Exponentiation**: `(n, r)^k = (n^k, merge_k(r))`

Where `merge` is a configurable merge function (e.g., sum, max, min).

### Metric Structure

The ℕᴿ-metric with parameter λ:

```
d_λ((n₁, r₁), (n₂, r₂)) = |n₁ - n₂| + λ · |r₁ - r₂|
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/Read-me.md.git
cd Read-me.md

# No dependencies required — uses Python standard library only!
```

**Requirements**: Python 3.7+

## 💻 Usage

### Basic Examples

```python
from Nr_metric import NR, merge_sum, merge_max, d_lambda

# Create NR numbers
a = NR(n=5, r=1.5)
b = NR(n=3, r=2.0)

# Arithmetic operations
sum_result = a.add(b, merge_sum)
# NR(n=8, r=3.5)

product = a.mul(b, merge_max)
# NR(n=15, r=2.0)

power = a.pow(3, merge_sum)
# NR(n=125, r=4.5)

# Metric distance
distance = d_lambda(a, b, lam=0.5)
# |5-3| + 0.5 * |1.5-2.0| = 2.25
```

### Advanced: Iso-Depth Filtering

Find all NR numbers at a specific recursive depth:

```python
from Nr_metric import iso_depth

nodes = [NR(1, 1.0), NR(2, 2.0), NR(3, 2.0), NR(4, 3.0)]
depth_2 = iso_depth(nodes, target_r=2.0)
# [NR(n=2, r=2.0), NR(n=3, r=2.0)]
```

### Recursive Ratio Analysis

Measure sensitivity to depth perturbations:

```python
from Nr_metric import recursive_ratio

def observable(x: NR) -> float:
    return x.n * x.r

ratio = recursive_ratio(NR(5, 1.0), delta=0.1, observable=observable)
# R = F(5, 1.1) / F(5, 1.0) = 5.5 / 5.0 = 1.1
```

## 🔧 API Reference

### `NR` Class

**Immutable dataclass** representing a recursive natural number.

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `add(other, merge)` | `other: NR`, `merge: MergeFn` | `NR` | Addition with custom merge |
| `mul(other, merge)` | `other: NR`, `merge: MergeFn` | `NR` | Multiplication with custom merge |
| `pow(k, merge)` | `k: int`, `merge: MergeFn` | `NR` | Exponentiation to power k |

### Merge Functions

- **`merge_sum(r, s)`**: Returns `r + s` (additive combination)
- **`merge_max(r, s)`**: Returns `max(r, s)` (supremum combination)

### Metric & Analysis Functions

- **`d_lambda(a, b, lam)`**: Weighted ℕᴿ-metric distance
- **`iso_depth(nodes, target_r, tol=1e-9)`**: Filter nodes by recursive depth
- **`recursive_ratio(a, delta, observable)`**: Sensitivity ratio for observables

## 🧮 Mathematical Applications

This framework has potential applications in:

- **Computational Complexity**: Modeling algorithm depth with recursive structure
- **Type Theory**: Representing types with complexity measures
- **Graph Theory**: Weighted graphs with discrete-continuous edge properties
- **Information Theory**: Hierarchical data structures with depth encoding

## 🤝 Contributing

Contributions welcome! This is an exploratory mathematical framework. Ideas for extensions:

1. Implement additional merge functions (min, product, harmonic mean)
2. Extend to ℤᴿ (integers) or ℚᴿ (rationals)
3. Develop visualization tools for ℕᴿ metric spaces
4. Prove topological properties of (ℕᴿ, d_λ)

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](license) file for details.

Copyright © 2025 Nicholas Reid Angell

## 📬 Contact

**Nicholas Reid Angell**
Boca Raton, FL
November 2025

---

*"Extending the natural numbers, one recursive depth at a time."*
