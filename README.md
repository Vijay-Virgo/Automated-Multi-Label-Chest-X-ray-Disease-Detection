# 🫁 Advanced Chest X-ray Disease Detection System

A state-of-the-art Streamlit application for analyzing chest X-ray images and detecting 15 different thoracic diseases using ensemble AI models and advanced image processing techniques.

## ✨ Key Features

### 🔬 **Advanced AI Models**
- **Vision Transformer (ViT-B/16)**: State-of-the-art attention-based model
- **ResNet50**: Deep residual network for robust feature extraction
- **DenseNet121**: Dense connectivity for better gradient flow
- **Ensemble Approach**: Combines predictions from multiple models for higher accuracy

### 🖼️ **Enhanced Image Processing**
- **CLAHE Enhancement**: Contrast Limited Adaptive Histogram Equalization
- **Sharpness Enhancement**: Improved edge detection and feature visibility
- **Multi-scale Processing**: Handles various image sizes and resolutions
- **Quality Validation**: Ensures image integrity before analysis

### 📊 **Comprehensive Analysis**
- **15 Disease Classes**: Covers major thoracic conditions
- **Severity Assessment**: High/Moderate/Low risk classification
- **Confidence Metrics**: Uncertainty quantification and prediction stability
- **Clinical Integration**: Age, gender, and view position consideration

### 🎯 **Disease Detection Capabilities**
- **Atelectasis**: Lung collapse detection
- **Cardiomegaly**: Heart enlargement analysis
- **Consolidation**: Lung tissue abnormality detection
- **Edema**: Fluid accumulation identification
- **Effusion**: Pleural space fluid detection
- **Emphysema**: Chronic lung disease analysis
- **Fibrosis**: Scar tissue identification
- **Hernia**: Organ protrusion detection
- **Infiltration**: Abnormal substance detection
- **Mass**: Tumor and growth identification
- **Nodule**: Small spot detection
- **Pleural Thickening**: Lung lining analysis
- **Pneumonia**: Infection detection
- **Pneumothorax**: Lung collapse analysis
- **No Finding**: Normal X-ray confirmation

## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- CUDA-compatible GPU (optional, for faster processing)

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd Project_Final_Phase
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application
```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`

## 📱 How to Use

### 1. **Upload Your Model** (Optional)
- If you have a trained model file (.pickle or .pkl), upload it in the "Upload Your Trained Model" section
- The app will automatically detect and use your model
- Without a model, the app runs in enhanced demo mode

### 2. **Upload X-ray Image**
- Supported formats: JPG, JPEG, PNG
- The app automatically handles various image sizes
- Enable image enhancement for better analysis results

### 3. **Provide Clinical Information**
- **Patient Age**: Age in years (0-120)
- **Gender**: Male/Female selection
- **View Position**: PA (Posteroanterior) or AP (Anteroposterior)
- **Pixel Spacing**: X and Y resolution in millimeters
- **Image Dimensions**: Width and height in pixels

### 4. **Analyze Results**
- **Disease Detection**: Identified conditions with confidence levels
- **Severity Assessment**: Risk level classification for each disease
- **Confidence Metrics**: Overall confidence, disease confidence, uncertainty, and stability
- **Visual Analysis**: Enhanced probability charts and confidence metrics

## 🔧 Advanced Settings

### **Prediction Threshold**
- Adjustable from 0.1 to 0.9
- Higher values = more conservative predictions
- Lower values = more sensitive detection

### **Image Enhancement**
- **CLAHE**: Improves contrast and visibility
- **Sharpness**: Enhances edge detection
- **Quality Validation**: Ensures optimal analysis conditions

### **Display Options**
- **Probability Charts**: Visual representation of predictions
- **Confidence Metrics**: Detailed confidence analysis
- **Severity Indicators**: Color-coded risk levels

## 🏥 Medical Disclaimer

⚠️ **IMPORTANT**: This AI system is designed for **educational and research purposes only**. 

- **NOT for clinical diagnosis** or treatment decisions
- **NOT a replacement** for qualified healthcare professionals
- **Always consult** medical experts for medical advice
- **Use at your own risk** and responsibility

## 🎭 Demo Mode

When no trained model is available, the application runs in **Enhanced Demo Mode**:
- **Realistic Simulations**: Age and gender-aware predictions
- **Pattern Recognition**: Consistent results for same inputs
- **Educational Purpose**: Demonstrates system capabilities
- **No Medical Value**: Results are simulated only

## 📊 Performance Metrics

### **Confidence Indicators**
- **Overall Confidence**: Average prediction confidence
- **Disease Confidence**: Confidence in detected conditions
- **Uncertainty**: Measure of prediction doubt
- **Stability**: Consistency of predictions

### **Severity Levels**
- 🔴 **High**: Critical conditions requiring immediate attention
- 🟡 **Moderate**: Conditions needing monitoring
- 🟢 **Low**: Minor conditions with low risk

## 🛠️ Technical Architecture

### **Frontend**
- **Streamlit**: Modern web interface
- **Responsive Design**: Works on desktop and mobile
- **Interactive Elements**: Real-time parameter adjustment

### **Backend**
- **PyTorch**: Deep learning framework
- **OpenCV**: Image processing and enhancement
- **Scikit-learn**: Machine learning utilities
- **NumPy/Pandas**: Data manipulation

### **AI Models**
- **Pre-trained Models**: State-of-the-art architectures
- **Feature Extraction**: Multi-model ensemble approach
- **Transfer Learning**: Leverages ImageNet pre-training

## 🔍 Troubleshooting

### **Common Issues**

1. **Model Loading Errors**
   - Check internet connection for pre-trained models
   - Ensure CUDA compatibility if using GPU
   - Verify Python version compatibility

2. **Image Processing Issues**
   - Ensure image format is supported (JPG, PNG)
   - Check image file integrity
   - Try with different image sizes

3. **Performance Issues**
   - Use GPU acceleration if available
   - Reduce image resolution for faster processing
   - Close other applications to free memory

### **Performance Optimization**
- **GPU Acceleration**: Significantly faster processing
- **Image Resolution**: Balance between quality and speed
- **Batch Processing**: Process multiple images efficiently

## 📈 Future Enhancements

### **Planned Features**
- **Real-time Analysis**: Live video stream processing
- **Batch Processing**: Multiple image analysis
- **Export Results**: PDF reports and data export
- **API Integration**: RESTful API for external access
- **Mobile App**: Native mobile application

### **Model Improvements**
- **Custom Training**: User-specific model fine-tuning
- **Active Learning**: Continuous model improvement
- **Multi-modal**: Integration with other medical data

## 🤝 Contributing

We welcome contributions to improve this system:

1. **Fork the repository**
2. **Create a feature branch**
3. **Make your changes**
4. **Submit a pull request**

### **Areas for Contribution**
- **Model Architecture**: New AI model implementations
- **Image Processing**: Enhanced preprocessing techniques
- **User Interface**: Improved UX/UI design
- **Documentation**: Better guides and tutorials
- **Testing**: Comprehensive test coverage

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **Medical Imaging Community**: For dataset contributions
- **Open Source Projects**: PyTorch, Streamlit, OpenCV
- **Research Community**: For advancing medical AI
- **Healthcare Professionals**: For domain expertise

## 📞 Support

For questions, issues, or contributions:
- **GitHub Issues**: Report bugs and feature requests
- **Documentation**: Comprehensive guides and tutorials
- **Community**: Join our discussion forums

---

**Built with ❤️ for the medical AI community** 