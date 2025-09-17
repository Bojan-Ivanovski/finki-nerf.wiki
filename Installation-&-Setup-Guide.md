## 🛠️ Installation 

1. **Clone the Repository**
   ```bash
   git clone https://gitlab.com/your-org/finki-nerf.git
   cd finki-nerf
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # or
   venv\Scripts\activate  # Windows
   ```

3. **Install Dependencies**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

## 🔧 Dependencies

### Core Dependencies
```txt
tensorflow>=2.8.0
keras>=2.8.0
numpy>=1.21.0
h5py>=3.6.0
matplotlib>=3.5.0
scikit-image>=0.19.0
python-dotenv>=0.19.0
```

### Development Dependencies (Optional)
```txt
pytest>=7.0.0
black>=22.0.0
flake8>=4.0.0
mypy>=0.950
jupyter>=1.0.0
```

## 📁 Data Setup

### Directory Structure
Create the following directory structure for your datasets:

```
finki-nerf/
├── data/
│   ├── train_dataset_synthetic/
│   │   ├── lego/
│   │   ├── chair/
│   │   ├── drums/
│   │   └── ...
│   ├── test_dataset_synthetic/
│   └── val_dataset_synthetic/
├── outputs/              # Generated images
└── models/              # Saved model checkpoints
```

### Downloading NeRF Synthetic Dataset

1. **Download Dataset**
   ```bash
   # Create data directory
   mkdir -p data
   cd data

   # Download NeRF synthetic dataset
   wget https://drive.google.com/uc?id=18JxhpWD-4ZmuFKLzKlAw-w5PpzZxXOcG -O nerf_synthetic.zip
   unzip nerf_synthetic.zip
   mv nerf_synthetic train_dataset_synthetic
   ```

2. **Verify Dataset Structure**
   ```bash
   ls train_dataset_synthetic/
   # Should show: chair drums ficus hotdog lego materials mic ship
   ```

### Environment Variables Setup

1. **Create Environment File**
   ```bash
   cp .env.example .env  # If .env.example exists
   # or create .env manually
   ```

2. **Configure Paths** (Optional)
   ```bash
   # .env file content
   SYNTHETIC_TRAIN_DATA_PATH=./data/train_dataset_synthetic
   SYNTHETIC_TEST_DATA_PATH=./data/test_dataset_synthetic
   SYNTHETIC_VAL_DATA_PATH=./data/val_dataset_synthetic
   ```

## ✅ Verification

### Test Basic Installation
```bash
python main.py --help
```
Expected output:
```
usage: main.py [-h] [--log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}]
               [--model-name MODEL_NAME]
               {train,predict,data-length} ...

FINKI-NeRF Command Line Interface (CLI)
...
```

### Test Dataset Access
```bash
python main.py train --list-objects
```
Expected output:
```
Objects in dataset: ['chair', 'drums', 'ficus', 'hotdog', 'lego', 'materials', 'mic', 'ship']
```

### Test GPU Availability (If Using GPU)
```python
python -c "import tensorflow as tf; print('GPU Available:', tf.config.list_physical_devices('GPU'))"
```

## 🔄 Updates and Upgrades

### Updating Dependencies
```bash
pip install --upgrade -r requirements.txt
```

### Updating Code
```bash
git pull origin main
# Check if new dependencies were added
pip install -r requirements.txt
```

---

**Next Steps**: Once installation is complete, proceed to the [CLI Usage Guide](CLI-Usage.md) to learn how to use FINKI-NeRF.