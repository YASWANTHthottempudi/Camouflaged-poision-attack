# ML_FINAL_IMPLEMENTATION: Camouflaged Poison Attack Research

## Overview

This repository contains the final implementation of research on camouflaged poison attacks against machine learning models. The project focuses on developing and evaluating stealthy adversarial attacks that can compromise model performance while maintaining visual similarity to clean images.

## Project Structure

```
ML_Imagenette/
├── models/                          # Model implementations
│   ├── cnn_imagenette_attack.py    # CNN attack implementation
│   ├── resnet_vgg_imagenette_attack.py  # ResNet/VGG attack
│   └── svm_imagenette_attack.py    # SVM attack implementation
├── output_imagenette/               # Results and visualizations
│   ├── comprehensive_attack_summary.md
│   ├── dataset_visualization/       # Dataset analysis
│   └── sample_images/              # Attack examples
├── improved_imagenette_attacks.py   # Main attack implementation
├── imagenette_loader.py             # Data loading utilities
├── run_imagenette_attacks.py       # Execution script
├── create_visualizations.py         # Visualization generation
└── requirements_imagenette.txt      # Dependencies
```

## Key Features

### 1. Multiple Attack Types
- **Poison Attacks**: Traditional adversarial attacks
- **Camouflage Attacks**: Stealthy attacks with visual similarity
- **Hybrid Approaches**: Combined attack strategies

### 2. Model Support
- **CNN Models**: Custom convolutional neural networks
- **ResNet/VGG**: Pre-trained deep learning models
- **SVM**: Support Vector Machine implementations

### 3. Comprehensive Evaluation
- Attack success rates
- Stealth analysis
- Performance metrics
- Visual comparisons

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YASWANTHthottempudi/Camouflaged-poision-attack.git
cd Camouflaged-poision-attack
```

2. Install dependencies:
```bash
pip install -r requirements_imagenette.txt
```

## Usage

### Running Attacks

Execute the main attack script:
```bash
python run_imagenette_attacks.py
```

### Generating Visualizations

Create comprehensive visualizations:
```bash
python create_visualizations.py
```

### Individual Model Attacks

Run specific model attacks:
```bash
python models/cnn_imagenette_attack.py
python models/resnet_vgg_imagenette_attack.py
python models/svm_imagenette_attack.py
```

## Dataset

The project uses the ImageNette dataset, a subset of ImageNet with 10 classes:
- Tench (fish)
- English springer (dog)
- Cassette player
- Chain saw
- Church
- French horn
- Garbage truck
- Gas pump
- Golf ball
- Parachute

## Results

The implementation provides:
- **Attack Success Rates**: Quantitative analysis of attack effectiveness
- **Stealth Metrics**: Evaluation of attack visibility
- **Performance Impact**: Model accuracy degradation analysis
- **Visual Comparisons**: Before/after attack image comparisons

## Key Findings

1. **Camouflage Effectiveness**: Stealth attacks achieve high success rates while maintaining visual similarity
2. **Model Vulnerability**: Different architectures show varying susceptibility to attacks
3. **Detection Challenges**: Camouflaged attacks are harder to detect than traditional poison attacks

## Documentation

- `comprehensive_attack_summary.md`: Detailed analysis of attack results
- `README_imagenette.md`: Dataset-specific documentation
- `RUNTIME_ERROR_FIXES.md`: Troubleshooting guide
- `MODEL_TEST_RESULTS.md`: Model performance documentation

## Contributing

This is a research implementation. For questions or contributions, please refer to the documentation files or create an issue.

## License

This project is for research purposes. Please ensure compliance with relevant data usage and research ethics guidelines.

## Contact

For questions about this implementation, please refer to the documentation files in the repository.

---

**Note**: This repository contains research code for educational and research purposes. The attacks demonstrated are for defensive research and should not be used maliciously. 