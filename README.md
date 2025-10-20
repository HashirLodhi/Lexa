# ✨ Lexa - AI-Generated Text Detector

Lexa is an intelligent text analysis tool that detects whether a given text was written by artificial intelligence or a human. Built with the power of the RADAR-Vicuna-7B model, Lexa provides confidence scores for both AI-generated and human-written content.

## 🎯 Features

- **Accurate Detection**: Uses the fine-tuned RADAR-Vicuna-7B model for reliable AI text classification
- **Confidence Scores**: Get precise confidence percentages for both AI-generated and human-written text
- **User-Friendly Interface**: Interactive Gradio-based web interface for easy analysis
- **Example Galleries**: Pre-loaded examples of both AI-generated and human-written text to test the detector
- **Real-time Analysis**: Instant results as you paste and analyze text

## 🚀 Quick Start

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/lexa.git
cd lexa
```

2. Install required dependencies:
```bash
pip install gradio transformers torch numpy
```

### Running the Application

Simply execute the app:
```bash
python app.py
```

The application will launch and be accessible in your web browser. The model will automatically download on first run and be cached locally.

## 📋 Requirements

- Python 3.8+
- PyTorch
- Transformers
- Gradio
- NumPy

## 🏗️ How It Works

Lexa uses a sequence classification model (RADAR-Vicuna-7B) to analyze text and determine its origin:

1. **Text Input**: Users paste text into the input field
2. **Tokenization**: The text is tokenized with a maximum length of 512 tokens
3. **Model Inference**: The model processes the tokenized text and outputs logits
4. **Probability Calculation**: Log-softmax is applied to convert logits to probabilities
5. **Results Display**: Confidence scores are displayed as percentages and visual sliders

### Model Details

- **Model ID**: `TrustSafeAI/RADAR-Vicuna-7B`
- **Task**: Sequence Classification (Binary)
- **Input**: Text (up to 512 tokens)
- **Output**: Probability of AI-generated vs. Human-written text

## 📊 Example Use Cases

- Verify authenticity of student essays and academic submissions
- Check blog posts and articles for AI involvement
- Analyze social media content and online reviews
- Validate content authenticity for publications
- Research and development for AI detection systems

## 🧪 Testing

The application comes with pre-loaded examples in two categories:

### AI-Generated Examples
Sample AI-created texts demonstrating Lexa's detection capabilities, including verbose descriptions and formal narratives.

### Human-Written Examples
Real human-written content from news articles, technical documentation, and historical texts.

Try clicking on any example to see how Lexa analyzes it!

## 💡 Tips for Best Results

- Use text samples with sufficient length (longer texts yield more reliable results)
- Paste complete sentences and paragraphs for accurate analysis
- Test with the provided examples to understand the model's behavior
- Remember that Lexa is a probabilistic model and isn't 100% accurate

## 🔧 Customization

You can customize the application by modifying the following:

- **Device**: Change `device = "cpu"` to `device = "cuda"` for GPU acceleration
- **Max Length**: Adjust `max_length=512` for longer or shorter text processing
- **Theme**: Modify `theme=gr.themes.Soft()` to change the UI appearance
- **Examples**: Add or remove examples in `AI_texts` and `Human_texts` lists

## ⚙️ Configuration

```python
model_id = "TrustSafeAI/RADAR-Vicuna-7B"  # Model to use
device = "cpu"  # Change to "cuda" for GPU
model_cache_dir = "./lexa_model_cache"   # Cache location
```

## 📝 License

This project uses the RADAR-Vicuna-7B model from TrustSafeAI. Please refer to the original model's license for usage terms.

## 🙏 Acknowledgments

- Model: [RADAR-Vicuna-7B](https://huggingface.co/TrustSafeAI/RADAR-Vicuna-7B) by TrustSafeAI
- Framework: [Gradio](https://gradio.app/) for the beautiful UI
- Libraries: Built with [Transformers](https://huggingface.co/docs/transformers/) and [PyTorch](https://pytorch.org/)

## 📧 Support & Feedback

Found a bug or have suggestions? Feel free to open an issue or submit a pull request!

---

**Note**: While Lexa provides reliable detection, no AI detection system is perfect. Always use it as one tool among many for content verification.