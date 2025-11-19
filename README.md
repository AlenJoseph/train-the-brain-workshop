# 🧠 Train The Brain Workshop

**Learn Deep Learning with Hands-On TensorFlow/Keras Projects**

Build two complete neural networks from scratch! This workshop takes you from basic digit recognition to advanced convolutional networks for fashion classification.

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15+-orange.svg)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🎯 What You'll Build

### 📓 Project 1: MNIST Digit Classifier (Sequential API)
Build your first neural network to recognize handwritten digits!

- **Dataset**: 70,000 images of handwritten digits (0-9)
- **API**: Keras Sequential API (beginner-friendly)
- **Architecture**: Dense layers with Dropout
- **Accuracy**: ~97%+ on test data
- **Training Time**: ~2-3 minutes on CPU
- **Key Concepts**: 
  - Dense (fully connected) layers
  - Activation functions (ReLU, Softmax)
  - Dropout for regularization
  - Basic training loops

### 📓 Project 2: Fashion-MNIST Classifier (Functional API)
Level up with convolutional neural networks for image classification!

- **Dataset**: 70,000 images of 10 clothing categories
- **API**: Keras Functional API (advanced & flexible)
- **Architecture**: CNN with parallel branches
- **Accuracy**: ~90%+ on test data
- **Training Time**: ~5-7 minutes on CPU (faster with GPU)
- **Key Concepts**:
  - Convolutional layers (Conv2D)
  - Max pooling & batch normalization
  - Branching architectures
  - Feature extraction
  - Model visualization

---

## 🚀 Getting Started

### Option 1: Google Colab (Recommended - No Setup!)

**Easiest way to get started - works in your browser with free GPU!**

1. Go to [Google Colab](https://colab.research.google.com)
2. Click **File** → **Upload notebook**
3. Upload notebooks from the `notebooks/` folder
4. Click **Runtime** → **Run all**

**Benefits:**
- ✅ No installation required
- ✅ Free GPU access (trains ~10x faster)
- ✅ Pre-installed TensorFlow & libraries
- ✅ Works on any computer

### Option 2: Local Setup (Full Control)

**For developers who want to run locally:**

#### Prerequisites
- Python 3.11 or 3.10 (TensorFlow doesn't support 3.13 yet)
- 2GB free disk space
- 10 minutes setup time

#### Installation Steps

```bash
# 1. Clone or download this repository
git clone https://github.com/AlenJoseph/train-the-brain-workshop.git
cd train-the-brain-workshop

# 2. Create virtual environment with Python 3.11
python3.11 -m venv .venv311

# 3. Activate the virtual environment
source .venv311/bin/activate  # On macOS/Linux
# OR
.venv311\Scripts\activate     # On Windows

# 4. Install dependencies
pip install -r requirements.txt

# 5. Launch Jupyter
jupyter notebook
```

Then open notebooks in the `notebooks/` folder:
1. Start with `model_1_sequential_mnist.ipynb`
2. Progress to `model_2_functional_fashion.ipynb`

---

## 📂 Project Structure

```
train-the-brain-workshop/
├── notebooks/                           # 📓 Learning materials
│   ├── model_1_sequential_mnist.ipynb    # Project 1: Digit recognition
│   └── model_2_functional_fashion.ipynb  # Project 2: Fashion classification
├── requirements.txt                     # 📦 Python dependencies
├── README.md                            # 📖 This file
└── LICENSE                              # 📄 MIT License
```

**Note:** All code is self-contained in the notebooks - no external files needed!

---

## 📊 Model Architectures Comparison

| Feature | Sequential Model | Functional Model |
|---------|-----------------|------------------|
| **API Style** | Sequential (linear) | Functional (flexible) |
| **Dataset** | MNIST (digits) | Fashion-MNIST (clothing) |
| **Layer Types** | Dense only | Conv2D + Dense |
| **Parameters** | ~102,000 | ~321,000 |
| **Architecture** | Simple linear stack | Complex with branches |
| **Best For** | Simple patterns | Spatial/complex patterns |
| **Training Time** | 2-3 min (CPU) | 5-7 min (CPU) |
| **Complexity** | Beginner | Intermediate |

---

## ✨ What You'll Learn

### Core Deep Learning Concepts
- ✅ Neural network fundamentals
- ✅ Forward & backward propagation
- ✅ Loss functions & optimizers
- ✅ Training, validation & testing
- ✅ Overfitting & regularization
- ✅ Hyperparameter tuning

### Technical Skills
- ✅ **Data Handling**: Loading, normalization, reshaping
- ✅ **Model Building**: Sequential & Functional APIs
- ✅ **Layer Types**: Dense, Conv2D, Dropout, BatchNorm
- ✅ **Training**: Callbacks, early stopping, learning rate scheduling
- ✅ **Evaluation**: Accuracy, confusion matrices, predictions
- ✅ **Visualization**: Training curves, prediction plots

### APIs & Frameworks
- ✅ TensorFlow 2.x / Keras
- ✅ NumPy for array operations
- ✅ Matplotlib for visualization
- ✅ Scikit-learn for metrics

---

## 💡 Learning Tips

1. **Follow the Order** 📖
   - Start with Notebook 1 (Sequential API)
   - Master the basics before moving to Notebook 2
   - Don't skip the markdown explanations

2. **Run Cells Sequentially** ⚡
   - Execute cells in order (top to bottom)
   - Don't skip cells - they build on each other
   - Re-run if you get errors

3. **Experiment Freely** 🔬
   - Change hyperparameters and see what happens
   - Try different architectures
   - Break things and learn from errors
   - That's how you learn!

4. **Use GPU When Possible** 🚀
   - In Colab: Runtime → Change runtime type → GPU
   - Trains ~10x faster
   - Completely free!

5. **Take Notes** 📝
   - Add your own markdown cells
   - Document what works and what doesn't
   - Keep a learning journal

---

## 🐛 Troubleshooting

### TensorFlow Won't Install
**Problem:** `ERROR: No matching distribution found for tensorflow`

**Solution:**
- Use Python 3.11 or 3.10 (not 3.13)
- Verify version: `python --version`
- Create fresh venv: `python3.11 -m venv .venv311`

### Jupyter Won't Start
**Problem:** `jupyter: command not found`

**Solution:**
- Make sure virtual environment is activated
- Check: `which jupyter` should point to `.venv311/bin/jupyter`
- Reinstall: `pip install jupyter`

### Out of Memory Errors
**Problem:** Training crashes with memory error

**Solution:**
- Reduce batch size (try 32 instead of 64)
- Use smaller validation split
- Close other applications
- Use Colab with GPU

### Import Errors
**Problem:** `ModuleNotFoundError: No module named 'tensorflow'`

**Solution:**
- Activate virtual environment first
- Install requirements: `pip install -r requirements.txt`
- Restart Jupyter kernel

---

## 📚 Additional Resources

### Official Documentation
- [TensorFlow Tutorials](https://www.tensorflow.org/tutorials)
- [Keras Documentation](https://keras.io/)
- [Python Machine Learning](https://github.com/rasbt/python-machine-learning-book)

### Datasets
- [MNIST Database](http://yann.lecun.com/exdb/mnist/)
- [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist)

### Learn More
- [Deep Learning Specialization (Coursera)](https://www.coursera.org/specializations/deep-learning)
- [Fast.ai Practical Deep Learning](https://course.fast.ai/)
- [3Blue1Brown Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)

---

## 🎓 Next Steps

After completing both notebooks, try:

1. **Modify Architectures**
   - Add/remove layers
   - Change layer sizes
   - Try different activation functions

2. **Tune Hyperparameters**
   - Learning rate
   - Batch size
   - Number of epochs
   - Dropout rates

3. **Try New Datasets**
   - CIFAR-10 (color images)
   - Kaggle datasets
   - Your own images

4. **Build Something New**
   - Combine techniques from both notebooks
   - Create your own project
   - Share your work!

---

## 🤝 Contributing

Found a bug or want to improve the notebooks?

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**TL;DR:** You can use, modify, and distribute this code freely!

---

## 👨‍💻 Author

**Alen Joseph**
- GitHub: [@AlenJoseph](https://github.com/AlenJoseph)
- Repository: [train-the-brain-workshop](https://github.com/AlenJoseph/train-the-brain-workshop)

---

## 🙏 Acknowledgments

- **Datasets**: MNIST by Yann LeCun, Fashion-MNIST by Zalando Research
- **Framework**: TensorFlow & Keras teams
- **Inspiration**: Making deep learning accessible to everyone

---

## ⭐ Star This Repo!

If you found this workshop helpful, please give it a star! ⭐

It helps others discover this resource and motivates me to create more content.

---

**Happy Learning! 🚀 Let's train those brains!**

*Built with ❤️ for the deep learning community*
