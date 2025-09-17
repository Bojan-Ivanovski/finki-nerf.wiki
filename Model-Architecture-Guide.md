## 🏗️ Architecture Overview

FINKI-NeRF implements the complete NeRF architecture as specified in the original paper, consisting of:

1. **Dual Network Architecture**: Coarse and Fine networks
2. **Positional Encoding**: High-frequency detail capture
3. **Hierarchical Volume Sampling**: Coarse-to-fine ray sampling
4. **Volume Rendering**: Physical light transport simulation

```
Input Ray (origin + direction)
        ↓
   Coarse Sampling (64 points)
        ↓
   Positional Encoding (60D positions, 24D directions)
        ↓
   Coarse Network (8 layers, 256 neurons)
        ↓
   Coarse RGB + Density
        ↓
   Importance Sampling (128 additional points)
        ↓
   Fine Network (8 layers, 256 neurons + 4 layers, 128 neurons)
        ↓
   Fine RGB + Volume Rendering
        ↓
   Final RGB Color
```

## 🔧 Network Architecture Details

### NeRF Model Configuration

```python
# Network Specifications (model/__init__.py:54-81)
class NeRFModel(Model):
    def __init__(self, options):
        # Density Network: 8 layers, 256 neurons each
        self.density_layers = [Dense(256, activation='relu') for _ in range(8)]
        self.density_output = Dense(1, activation='relu')     # σ output
        self.density_feature = Dense(256)                     # Features for color network

        # Color Network: 4 layers, 128 neurons each
        self.color_layers = [Dense(128, activation='relu') for _ in range(4)]
        self.color_output = Dense(3, activation='sigmoid')    # RGB output
```

### Network Input Processing

#### 1. Coordinate Normalization
Scene coordinates are normalized to [-1, 1]:
```python
def _normalize_coordinates(self, coords):
    # model/__init__.py:118-122
    scene_min = [-1.0, -1.0, -1.0]
    scene_max = [1.0, 1.0, 1.0]
    normalized = 2.0 * (coords - scene_min) / (scene_max - scene_min) - 1.0
    return normalized
```

#### 2. Positional Encoding
High-frequency functions are encoded using sinusoidal functions:
```python
def _positional_encoding(self, x, L):
    # model/__init__.py:178-185
    encodings = []
    for i in range(L):
        freq = (2.0 ** i) * π
        encodings.append(sin(freq * x))
        encodings.append(cos(freq * x))
    return concatenate(encodings)
```

**Encoding Specifications:**
- **Positions**: L=10 → 60D encoding (3×2×10)
- **Directions**: L=4 → 24D encoding (3×2×4)

### Skip Connections
The density network uses skip connections at the middle layer:
```python
def _calculate_density(self, x):
    # model/__init__.py:138-149
    input_x = x  # Store original input
    skip_layer_idx = len(self.density_layers) // 2  # Layer 4

    for i, layer in enumerate(self.density_layers):
        x = layer(x)
        if i == skip_layer_idx - 1:  # After layer 3
            x = concatenate([x, input_x])  # Skip connection
```

## 🎯 Hierarchical Sampling Strategy

### Coarse Sampling
Initial samples are uniformly distributed along the ray:
```python
# trainer.py:218-229
t_vals = linspace(0.0, 1.0, N_coarse)  # N_coarse = 64
z_vals_coarse = near * (1.0 - t_vals) + far * t_vals

# Add stratified sampling noise
mids = 0.5 * (z_vals_coarse[:-1] + z_vals_coarse[1:])
upper = concatenate([mids, z_vals_coarse[-1:]])
lower = concatenate([z_vals_coarse[:1], mids])
t_rand = random_uniform(z_vals_coarse.shape)
z_vals_coarse = lower + (upper - lower) * t_rand
```

### Importance Sampling
Additional samples are placed based on coarse network weights:
```python
# tools/__init__.py:75-104
def sample_pdf(bins, weights, N_importance, det=False):
    # Convert weights to PDF
    weights += 1e-5  # Prevent division by zero
    pdf = weights / reduce_sum(weights, axis=-1, keepdims=True)

    # Compute CDF
    cdf = cumsum(pdf, axis=-1)
    cdf = concatenate([zeros_like(cdf[:, :1]), cdf], axis=-1)

    # Inverse transform sampling
    u = random_uniform([batch_size, N_importance])
    inds = searchsorted(cdf, u, side='right')

    # Linear interpolation
    below = maximum(0, inds - 1)
    above = minimum(cdf.shape[1] - 1, inds)
    # ... interpolation logic

    return samples  # N_importance = 128 additional samples
```

## 🔄 Training Process

### Dual Network Training
The `NeRFTrainer` class coordinates both networks:

```python
class NeRFTrainer(Model):
    def __init__(self, coarse_model, fine_model):
        self.coarse_model = coarse_model    # 64 samples
        self.fine_model = fine_model        # 64 + 128 = 192 samples
        self.N_coarse = 64
        self.N_fine = 128
```

### Loss Function
Combined loss from both networks:
```python
def train_step(self, data):
    # model/__init__.py:258-261
    coarse_loss = reduce_mean(square(coarse_rgb - target_rgb))
    fine_loss = reduce_mean(square(fine_rgb - target_rgb))
    total_loss = coarse_loss + fine_loss
    return total_loss
```

### Optimization
```python
# Adam optimizer with gradient clipping
trainer.compile(optimizer=Adam(5e-4, clipnorm=1.0))
```

## 📊 Input/Output Specifications

### Input Format
Each training sample consists of:
```python
# Ray data structure
rays: [batch_size, 2, 3]        # [origins, directions]
target_rgb: [batch_size, 3]     # Ground truth colors
```

### Network Inputs
```python
# Coarse network input
coarse_input: [batch_size, N_coarse, 2, 3]     # [points, directions]

# Fine network input
fine_input: [batch_size, N_coarse+N_fine, 2, 3] # [points, directions]
```

### Network Outputs
```python
# Both networks output
rgb_map: [batch_size, 3]        # Predicted RGB colors
weights: [batch_size, N, 1]     # Point weights for importance sampling
z_vals: [batch_size, N]         # Depth values along ray
```

## 🧪 Model Variations and Extensions

### Current Implementation
- ✅ Standard NeRF architecture
- ✅ Hierarchical sampling
- ✅ Positional encoding
- ✅ Skip connections
- ✅ Stratified sampling

### Potential Extensions
- 🔄 NeRF-W (unconstrained scenes)
- 🔄 Instant-NGP acceleration
- 🔄 Mip-NeRF anti-aliasing
- 🔄 NeRF++ unbounded scenes


## 📚 Code Structure

### Key Classes
- **`NeRFModel`**: Main network architecture
- **`NeRFTrainer`**: Training coordination
- **`NeRFModelOptions`**: Configuration management
- **`ModelManager`**: Model utilities
- **`TrainingManager`**: Training workflow

### Key Files
- **`model/__init__.py`**: Core model implementation
- **`tools/__init__.py`**: Utility functions
- **`main.py`**: CLI and workflow coordination

## 🎓 Learning Resources

### Paper References
1. **Original NeRF Paper**: Mildenhall et al., ECCV 2020
2. **Positional Encoding**: Tancik et al., NeurIPS 2020
3. **Volume Rendering**: Kajiya & Von Herzen, SIGGRAPH 1984

### Mathematical Background
- **Computer Vision**: Multiple view geometry
- **Computer Graphics**: Volume rendering, ray tracing
- **Deep Learning**: MLPs, skip connections, optimization

---