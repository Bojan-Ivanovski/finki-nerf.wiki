# FINKI-NeRF Project Wiki

Welcome to the **FINKI-NeRF** project documentation. This is an implementation of Neural Radiance Fields (NeRF) developed for the course Advanced Web Design at FINKI (Faculty of Computer Science and Engineering), following the original NeRF paper specifications.

Currently only implemented to work with the Synthetic Dataset.

## 🎯 Project Overview

**FINKI-NeRF** is an implementation of Neural Radiance Fields that enables the synthesis of novel views of complex 3D scenes from a sparse set of 2D images. The project implements the complete NeRF pipeline including:

- **Coarse and Fine Networks**: Following the hierarchical sampling strategy from the original paper
- **Positional Encoding**: High-frequency scene representation capabilities
- **Volume Rendering**: Physically-based rendering equation implementation
- **Synthetic Dataset Support**: Compatible with NeRF synthetic datasets
- **Command Line Interface**: User-friendly CLI for training and inference

## 📚 Documentation Structure

| Section | Description |
|---------|-------------|
| **[Installation & Setup](Installation-Setup.md)** | Complete installation guide and environment setup |
| **[CLI Usage Guide](CLI-Usage.md)** | Comprehensive command-line interface documentation |
| **[Model Architecture](Model-Architecture.md)** | Deep dive into the NeRF model implementation |
| **[Training Guide](Training-Guide.md)** | Step-by-step training procedures and best practices |
| **[Inference Guide](Inference-Guide.md)** | How to generate novel views from trained models |
| **[Video Generation Guide](Video-Generation-Guide.md)** | Create smooth video sequences and camera animations |
| **[Troubleshooting](Troubleshooting.md)** | Common issues and solutions |
| **[Development Guide](Development-Guide.md)** | Contributing to the project and development setup |

## 🚀 Quick Start

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **List Available Objects**
   ```bash
   python main.py train --list-objects
   ```

3. **Generate Training Data**
   ```bash
   python main.py train --generate-data-for-object lego --batch-size 10000
   ```

4. **Train the Model**
   ```bash
   python main.py train --data lego.h5 --epochs 100 --batch-size 10000
   ```

5. **Generate Novel Views**
   ```bash
   python main.py predict --create-boilerplate-from-object lego
   ```

6. **Create Video Sequences**
   ```bash
   python main.py video --path-type orbit --num-frames 60 --create-video
   ```

## 🏗️ Project Structure

```
src/
├── main.py                 # Main CLI entry point
├── model/                  # NeRF model implementation
│   └── __init__.py        # Model classes and training logic
├── data/                   # Data loading and management
│   └── __init__.py        # Dataset paths and configuration
│   └── train_dataset_synthetic # Synthetic dataset configured to work with this project
├── tools/                  # Utility functions
│   ├── __init__.py        # Core utilities (data loading, rendering)
│   ├── ray.py            # Ray-related operations
│   └── pixel.py          # Pixel-level data structures
├── composer/              # Orchestration and workflow
│   ├── __init__.py       # Camera and scene setup
│   └── synthentic_worker.py # Synthetic dataset handling
├── logs/                  # Logging utilities
└── outputs/              # Generated images and results
```

## 📈 Performance Specifications

| Component | Specification |
|-----------|---------------|
| **Density Network** | 8 layers, 256 neurons, ReLU activation |
| **Color Network** | 4 layers, 128 neurons, ReLU activation |
| **Coarse Samples** | 64 samples per ray |
| **Fine Samples** | 128 additional samples per ray |
| **Scene Bounds** | [-1, 1] for synthetic scenes |
| **Learning Rate** | 5e-4 with gradient clipping |

## 🔬 Research Background

This implementation is based on the paper:

> **NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis**

> Ben Mildenhall, Pratul P. Srinivasan, Matthew Tancik, Jonathan T. Barron, Ravi Ramamoorthi, Ren Ng

---

**Next Steps**: Start with the [Installation & Setup Guide](https://github.com/Bojan-Ivanovski/finki-nerf/wiki/Installation-&-Setup-Guide) to get your environment ready for FINKI-NeRF.