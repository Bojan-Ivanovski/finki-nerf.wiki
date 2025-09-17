## 🎯 Overview

The FINKI-NeRF CLI provides three main commands:
- **`train`**: Train NeRF models on synthetic datasets
- **`predict`**: Generate novel views from trained models
- **`data-length`**: Inspect dataset properties

## 📋 General Options

All commands support these global options:

```bash
python main.py [GLOBAL_OPTIONS] COMMAND [COMMAND_OPTIONS]
```

### Global Options

| Option | Default | Description |
|--------|---------|-------------|
| `--log-level` | `INFO` | Set logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`, `NOTSET`) |
| `--model-name` | `finki_nerf` | Name for saving/loading trained models |
| `-h, --help` | - | Show help message |

### Examples
```bash
# Use debug logging
python main.py --log-level DEBUG train --list-objects

# Use custom model name
python main.py --model-name my_lego_model train --data lego.h5

# Show help
python main.py --help
python main.py train --help
```

## 🚂 Train Command

Train NeRF models on synthetic datasets with various options.

### Basic Syntax
```bash
python main.py train [OPTIONS]
```

### Training Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--list-objects` | flag | - | List all available objects in dataset |
| `--generate-data-for-object` | str | - | Generate HDF5 data for specific object |
| `--data` | str | - | Path to preprocessed HDF5 rays file |
| `--data-set` | str | `Synthetic` | Dataset type (`Synthetic`) |
| `--eager` | flag | - | Enable TensorFlow eager execution |
| `--batch-size` | int | `10000` | Training batch size |
| `--sample-size` | int | `1000` | Ray sample size per batch |
| `--epochs` | int | `10` | Number of training epochs |

### Training Workflows

#### 1. Explore Available Objects
```bash
python main.py train --list-objects
```
**Output:**
```
Objects in dataset: ['chair', 'drums', 'ficus', 'hotdog', 'lego', 'materials', 'mic', 'ship']
```

#### 2. Generate Training Data
```bash
# Generate data for a specific object
python main.py train --generate-data-for-object lego --batch-size 10000
```

This creates `lego.h5` containing:
- Ray origins and directions
- Ground truth colors
- Pixel coordinates
- Scene metadata

#### 3. Train the Model
```bash
# Basic training
python main.py train --data lego.h5

# Advanced training with custom parameters
python main.py train \
    --data lego.h5 \
    --batch-size 20000 \
    --sample-size 2000 \
    --epochs 50 \
    --model-name lego_model
```

#### 4. Resume Training
If model checkpoints exist, you'll be prompted:
```
Model `coarse_finki_nerf.weights.h5` already exists, load and continue training? (Y/N):
```

#### 5. Debug Training
```bash
# Enable eager execution for debugging
python main.py --log-level DEBUG train --data lego.h5 --eager
```

### Training Parameters Deep Dive

#### Batch Size (`--batch-size`)
- **Purpose**: Number of training steps per epoch
- **Impact**: Higher values = longer epochs, more stable gradients
- **Recommendations**:
  - Small datasets: 5,000-10,000
  - Large datasets: 20,000-50,000
- **Memory considerations**: Larger batch sizes require more GPU memory

#### Sample Size (`--sample-size`)
- **Purpose**: Number of rays processed per training step
- **Impact**: Higher values = more stable gradients, slower training
- **Recommendations**:
  - Development: 500-1,000
  - Production: 2,000-4,000
- **Rule of thumb**: sample_size ≤ batch_size

#### Epochs (`--epochs`)
- **Purpose**: Number of complete passes through the data per batch
- **Impact**: Higher values = more training per batch
- **Recommendations**:
  - Quick testing: 5-10
  - Full training: 50-200

### Training Output Files

Training generates these files:
```
coarse_[model_name].weights.h5    # Coarse network weights
fine_[model_name].weights.h5      # Fine network weights
```

## 🔮 Predict Command

Generate novel views from trained models.

### Basic Syntax
```bash
python main.py predict [OPTIONS]
```

### Prediction Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--create-boilerplate-from-object` | str | - | Use object's camera positions |

### Prediction Workflow

#### 1. Generate Novel View
```bash
# Use predefined camera positions (NOT RECOMENDED, TOO RANDOM RESULTS)
python main.py predict 

# Use specific object's camera positions
python main.py predict --create-boilerplate-from-object lego
```

#### 2. Interactive Camera Selection
The system will present available camera positions:
```
Available positions: [<frame1>, <frame2>, <frame3>, <frame4>, <frame5>]
Pick a camera position (1,2,3,4,5): 3
```

#### 3. Output
Generated images are saved to:
```
outputs/prediction0.png
outputs/prediction1.png
...
```

### Camera Position Details

When using `--create-boilerplate-from-object`, the system:
1. Loads the specified object's dataset
2. Extracts the first 5 camera frames
3. Allows interactive selection
4. Generates 800x800 pixel renders

### Model Loading

The predict command automatically loads:
- `coarse_[model_name].weights.h5`
- `fine_[model_name].weights.h5`

**Error handling**: Clear error messages if models don't exist.

## 📊 Data-Length Command

Inspect dataset properties and statistics.

### Basic Syntax
```bash
python main.py data-length
```

### Output
```bash
Full length: (1000000, 11)
```

This shows:
- **1,000,000**: Total number of rays in the dataset
- **11**: Features per ray (3 origin + 3 direction + 3 color + 2 coordinates)

### Use Cases
- **Data validation**: Verify dataset was generated correctly
- **Memory planning**: Estimate training memory requirements
- **Performance tuning**: Choose appropriate batch sizes


## 📚 Command Reference Quick Sheet

```bash
# Basic commands
python main.py train --list-objects                           # List objects
python main.py train --generate-data-for-object OBJECT        # Generate data
python main.py train --data FILE.h5                          # Train model
python main.py predict                                        # Generate view
python main.py data-length                                    # Check dataset

# Common combinations
python main.py --model-name NAME train --data FILE.h5         # Custom model name
python main.py --log-level DEBUG COMMAND                      # Debug mode
python main.py train --data FILE.h5 --epochs N               # Custom epochs
python main.py predict --create-boilerplate-from-object OBJ   # Object-specific
```

---

**Next Steps**: Learn about the underlying model architecture in the [Model Architecture Guide](Model-Architecture.md).