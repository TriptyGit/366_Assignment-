# TOM24 Crop Disease & Pest Classification with XAI

A Streamlit web application that demonstrates Explainable AI (XAI) techniques for crop disease and pest classification using the TOM24 dataset.

## 📋 Project Overview

This application allows users to:
- Select from three trained models (CustomCNN, SqueezeNet1.1, EfficientNet-B0)
- Upload images or use sample images for prediction
- View top-3 predictions with confidence scores
- Compare five different XAI explanation methods:
  - Grad-CAM
  - Grad-CAM++
  - Eigen-CAM
  - Ablation-CAM
  - LIME
- Download visualization results

## 🏗️ Project Structure

```
project_folder/
│
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── README.md             # This file
│
├── models/               # Model weights directory
│   ├── custom_cnn_best.pt
│   ├── squeezenet_best.pth
│   └── efficientnet_best.pth
│
```

## 🚀 Setup Instructions

### 1. Clone/Download the Repository
```bash
# If using git
git clone [your-repository-url]
cd [project-folder]

# Or download and extract the files
```

### 2. Create Virtual Environment (Recommended)
```bash
# Using conda
conda create -n xai_app python=3.8
conda activate xai_app

# Or using venv
python -m venv xai_app
source xai_app/bin/activate  # On Windows: xai_app\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Place Model Weights
Create a `models/` folder in your project directory and place your trained model files:
- `custom_cnn_best.pt` (CustomCNN model)
- `squeezenet_best.pth` (SqueezeNet model)
- `efficientnet_best.pth` (EfficientNet model)

**Important:** Make sure the model files are named exactly as specified above.

### 5. Run the Application
```bash
streamlit run app.py
```

The application will open in your web browser at `http://localhost:8501`

## 📊 Dataset Information

**TOM24 Dataset Classes:**
1. `maize_diseases` - Diseases affecting maize crops
2. `maize_pests` - Pests affecting maize crops
3. `maize_pests_activities` - Pest activity signs on maize
4. `onion_diseases` - Diseases affecting onion crops
5. `onion_pests` - Pests affecting onion crops
6. `tomato_diseases` - Diseases affecting tomato crops
7. `tomato_pests` - Pests affecting tomato crops

## 🤖 Model Information

### 1. CustomCNN (LeafNetCNN)
- **Architecture:** Custom CNN with mixed kernel sizes
- **Features:** Asymmetric kernels (3x5, 1x3, 3x1), batch normalization, dropout
- **Input Size:** 224x224x3
- **Parameters:** ~500K (estimated)

### 2. SqueezeNet1.1
- **Architecture:** Lightweight CNN with Fire modules
- **Features:** Efficient design with fewer parameters
- **Input Size:** 224x224x3
- **Parameters:** ~1.2M

### 3. EfficientNet-B0
- **Architecture:** Compound scaling CNN
- **Features:** Mobile-optimized, depth-wise convolutions
- **Input Size:** 224x224x3
- **Parameters:** ~5.3M

## 🔍 XAI Methods Explained

### Gradient-based Methods
- **Grad-CAM:** Uses gradients to highlight important regions
- **Grad-CAM++:** Improved version with better localization
- **Eigen-CAM:** Uses principal components of feature maps

### Perturbation-based Methods
- **Ablation-CAM:** Removes parts of input to see impact
- **LIME:** Local surrogate model explanations

## 🎯 Usage Guide

1. **Select Model:** Choose from the dropdown in the sidebar
2. **Upload Image:** Use the file uploader or select a sample image
3. **View Predictions:** See top-3 predictions with confidence scores
4. **Analyze Explanations:** Compare the five XAI visualizations
5. **Download Results:** Save the explanation grid as PNG

## 🔧 Troubleshooting

### Common Issues

**Model Loading Errors:**
- Ensure model files are in the correct `models/` folder
- Check that file names match exactly
- Verify model files are not corrupted

**Memory Issues:**
- Reduce batch size in code if needed
- Close other applications to free RAM
- Use CPU instead of GPU for testing

**Import Errors:**
- Ensure all dependencies are installed: `pip install -r requirements.txt`
- Check Python version compatibility (3.7+ recommended)

### Performance Tips
- Use GPU if available for faster processing
- Resize large images before upload
- Close browser tabs to free memory

## 👥 Team members

- Tahura Akter Tripty (ID:2022-1-60-051)
- Md Sabbir Hossain  (ID:2022-3-60-024)
- Fayroz Tasnim Rowza (ID:2022-3-60-011)
- Mithila Mostofa Tonni (ID:2023-1-60-115)


## 📁 File Descriptions

- `app.py` - Main Streamlit application with all functionality
- `requirements.txt` - Python package dependencies
- `README.md` - Project documentation and setup guide
- `models/` - Directory containing trained model weights
- `sample_images/` - Optional directory for test images

## 🔒 Academic Integrity

This project represents original work by our team. External resources used:
- PyTorch framework for deep learning
- Streamlit for web application
- pytorch-grad-cam library for CAM methods
- LIME library for local explanations
- TOM24 dataset (properly cited in research)

## 📚 Dependencies

Core libraries:
- `streamlit` - Web application framework
- `torch` & `torchvision` - Deep learning framework
- `opencv-python` - Image processing
- `matplotlib` - Visualization
- `numpy` - Numerical computing
- `Pillow` - Image handling
- `lime` - Local explanations
- `pytorch-grad-cam` - Gradient-based explanations

## 🎓 Assignment Compliance

This project fulfills all requirements:
- ✅ Model selection dropdown
- ✅ Image upload and preview
- ✅ Top-3 predictions display
- ✅ Five XAI methods implemented
- ✅ Side-by-side explanation grid
- ✅ Download functionality
- ✅ Clean, intuitive UI
- ✅ Error handling
- ✅ Complete documentation

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify all setup steps are completed
3. Ensure model weights are correctly placed
4. Contact team members for assistance

