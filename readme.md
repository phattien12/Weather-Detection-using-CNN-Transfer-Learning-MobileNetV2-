<div style="font-family:Arial, sans-serif; line-height:1.6; max-width:1000px; margin:auto;">

<h1 style="color:#2c3e50;">🌦️ Weather Detection using CNN + Transfer Learning (MobileNetV2)</h1>

<p>
This project implements an <b>image classification system</b> to detect weather conditions using 
<b>Convolutional Neural Networks (CNN)</b> combined with <b>Transfer Learning</b> via <b>MobileNetV2</b>.
</p>

<hr>

<h2 style="color:#34495e;">📌 1. Overview</h2>

<p>
Weather detection from images is an important task in computer vision with applications in 
transportation, agriculture, and environmental monitoring. Instead of relying on sensors, 
this project uses image-based classification to recognize weather conditions such as:
</p>

<ul>
<li>☀️ Sunny</li>
<li>🌧️ Rainy</li>
<li>☁️ Cloudy</li>
<li>🌅 Sunrise</li>
</ul>

<p>
The model leverages <b>MobileNetV2</b>, a lightweight deep learning architecture designed for 
high performance with low computational cost. :contentReference[oaicite:0]{index=0}
</p>

<hr>

<h2 style="color:#34495e;">🧠 2. Model Architecture</h2>

<p>
The core of this project is based on <b>Transfer Learning</b>, where a pre-trained model 
(MobileNetV2 trained on ImageNet) is reused and fine-tuned for weather classification.
</p>

<ul>
<li><b>Base Model:</b> MobileNetV2 (pre-trained on ImageNet)</li>
<li><b>Feature Extraction:</b> CNN layers (frozen)</li>
<li><b>Classifier:</b>
  <ul>
    <li>GlobalAveragePooling</li>
    <li>Dense (128 neurons, ReLU)</li>
    <li>Dropout (0.3)</li>
    <li>Output layer (Softmax)</li>
  </ul>
</li>
</ul>

<p>
MobileNetV2 is specifically designed to be <b>lightweight, fast, and efficient</b>, making it 
ideal for environments with limited resources such as Google Colab T4 GPUs. :contentReference[oaicite:1]{index=1}
</p>

<hr>

<h2 style="color:#34495e;">📂 3. Dataset</h2>

<p>
The dataset used in this project is a <b>multi-class weather image dataset</b> downloaded directly 
from Kaggle.
</p>

<ul>
<li>Total images: ~1100+</li>
<li>Classes: 4</li>
<li>Structure: directory-based classification</li>
</ul>

<p>
Example structure:
</p>

<pre style="background:#f4f4f4; padding:10px; border-radius:5px;">
dataset/
 ├── Cloudy/
 ├── Rain/
 ├── Shine/
 └── Sunrise/
</pre>

<p>
Images are resized to <b>224x224</b> and normalized to <b>[0,1]</b> before training.
</p>

<hr>

<h2 style="color:#34495e;">⚙️ 4. Training Configuration</h2>

<ul>
<li>Framework: TensorFlow / Keras</li>
<li>Image Size: 224x224</li>
<li>Batch Size: 32</li>
<li>Optimizer: Adam</li>
<li>Loss Function: Categorical Crossentropy</li>
<li>Epochs: 10</li>
<li>Validation Split: 20%</li>
</ul>

<hr>

<h2 style="color:#34495e;">🚀 5. Training Results</h2>

<p>
The model achieves high performance even with a relatively small dataset:
</p>

<ul>
<li>✅ Training Accuracy: ~99%</li>
<li>✅ Validation Accuracy: ~91–93%</li>
</ul>

<p>
This demonstrates the effectiveness of transfer learning for small datasets.
</p>

<hr>

<h2 style="color:#34495e;">📊 6. Training Visualization</h2>

<p>
Accuracy curves show:
</p>

<ul>
<li>Stable convergence</li>
<li>No major overfitting</li>
<li>Good generalization</li>
</ul>

<hr>

<h2 style="color:#34495e;">🔍 7. Prediction Example</h2>

<p>
The model can predict weather conditions from images using:
</p>

<pre style="background:#f4f4f4; padding:10px; border-radius:5px;">
pred = model.predict(img)
label = np.argmax(pred)
</pre>

<p>
Example output:
</p>

<pre style="background:#f4f4f4; padding:10px; border-radius:5px;">
True: Sunrise
Pred: Sunrise
</pre>

<hr>

<h2 style="color:#34495e;">🧪 8. Random Testing from Dataset</h2>

<p>
Instead of external images, the model can test directly on random samples from the dataset:
</p>

<pre style="background:#f4f4f4; padding:10px; border-radius:5px;">
images, labels = next(train_data)
idx = np.random.randint(0, len(images))
</pre>

<p>
This ensures realistic evaluation based on training distribution.
</p>

<hr>

<h2 style="color:#34495e;">💾 9. Model Saving</h2>

<p>
The trained model is saved using:
</p>

<pre style="background:#f4f4f4; padding:10px; border-radius:5px;">
model.save("weather_model.keras")
</pre>

<p>
Note: Keras format is recommended over legacy HDF5.
</p>

<hr>

<h2 style="color:#34495e;">⚡ 10. Performance Optimization</h2>

<ul>
<li>Use GPU (Colab T4)</li>
<li>Reduce batch size if OOM</li>
<li>Freeze base model to reduce computation</li>
<li>Optional fine-tuning for higher accuracy</li>
</ul>

<hr>

<h2 style="color:#34495e;">📈 11. Key Advantages</h2>

<ul>
<li>🔥 Fast training</li>
<li>💡 High accuracy with small dataset</li>
<li>⚡ Lightweight model (MobileNetV2)</li>
<li>🚀 Easy deployment</li>
</ul>

<hr>

<h2 style="color:#34495e;">⚠️ 12. Limitations</h2>

<ul>
<li>Limited dataset size</li>
<li>May not generalize to extreme weather conditions</li>
<li>Class imbalance may affect accuracy</li>
</ul>

<hr>

<h2 style="color:#34495e;">🔮 13. Future Improvements</h2>

<ul>
<li>Use larger dataset</li>
<li>Apply data augmentation</li>
<li>Try advanced models (EfficientNet, ResNet)</li>
<li>Deploy as web app (Streamlit / Flask)</li>
</ul>

<hr>

<h2 style="color:#34495e;">👨‍💻 14. Author</h2>

<p>
Developed as a deep learning project using TensorFlow and Google Colab.
</p>

<hr>

<h2 style="color:#34495e;">⭐ 15. Conclusion</h2>

<p>
This project demonstrates how <b>Transfer Learning with MobileNetV2</b> can effectively solve 
image classification problems such as weather detection with high accuracy and low computational cost.
</p>

</div>