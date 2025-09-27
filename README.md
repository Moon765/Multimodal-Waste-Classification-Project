<h1 align="center">🗑️ Multimodal Waste Classification with Deep Learning</h1>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-red?logo=pytorch" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Computer%20Vision-ResNet18-blue?logo=opencv" alt="Computer Vision"/>
  <img src="https://img.shields.io/badge/Dataset-CVPR%202024-green" alt="Dataset"/>
</p>

<p align="center">
  <b>✨ Classifying garbage/waste categories using multimodal learning ✨</b><br>
  Leverages <b>ResNet18 transfer learning</b> and <b>PyTorch pipelines</b> for sustainable AI applications 🌍⚡.
</p>

---

<h2>📌 Project Overview</h2>
<p>
This project focuses on <b>waste classification</b> using deep learning techniques.  
We adopt a <b>multimodal approach</b>, incorporating image data (and potentially text metadata) for improved recognition of garbage categories.  
The backbone is a pretrained <b>ResNet18 CNN</b>, fine-tuned for our dataset.
</p>

---

<h2>⚡ Features</h2>
<ul>
  <li>🖼️ <b>Image Classification</b> – Pretrained ResNet18 adapted for garbage dataset</li>
  <li>🧩 <b>Custom PyTorch Dataset</b> – efficient data loading & preprocessing</li>
  <li>🔄 <b>Data Augmentation</b> – random crops, flips, normalization</li>
  <li>🎯 <b>Training Strategy</b> – Early stopping, learning rate scheduling</li>
  <li>📊 <b>Evaluation</b> – Accuracy, loss curves, confusion matrices</li>
</ul>

---

<h2>📂 Repository Structure</h2>


---

<h2>⚙️ Tech Stack</h2>
<ul>
  <li>🐍 Python (NumPy, Pandas, Matplotlib)</li>
  <li>🔥 PyTorch (ResNet18 transfer learning)</li>
  <li>📊 Scikit-learn (evaluation, confusion matrices)</li>
</ul>

---

<h2>🚀 Workflow</h2>
<ol>
  <li>Load & preprocess dataset (images + metadata)</li>
  <li>Initialize pretrained ResNet18 → freeze base layers</li>
  <li>Replace final FC layer → adapt to dataset classes</li>
  <li>Train model with early stopping & learning rate scheduling</li>
  <li>Evaluate on validation & test sets</li>
  <li>Visualize accuracy/loss trends and sample predictions</li>
</ol>

---

<h2>📊 Results</h2>
<ul>
  <li>✅ Successfully trained ResNet18 for waste classification</li>
  <li>📈 Achieved competitive validation accuracy</li>
  <li>⚠️ Performance varies depending on class imbalance & image quality</li>
</ul>

---

<h2>🌟 Future Improvements</h2>
<ul>
  <li>🧠 Integrate multimodal text features with images</li>
  <li>📐 Explore deeper networks (ResNet50, EfficientNet)</li>
  <li>⚡ Deploy as a mobile/web waste classification app</li>
</ul>

---

<h2>👨‍💻 Author</h2>
<p>
Developed as part of an <b>ENEL 645 project</b> on multimodal AI for sustainability 🌱
</p>

<p align="center">
  <i>“AI for a cleaner, smarter, and greener future ✨”</i>
</p>
