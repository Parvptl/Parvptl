# Hi, I'm Parv Patel

**Machine learning engineer working on computer vision, health signals and explainable ML.**

I'm a final-year B.Tech student in Data Science and Engineering at IIT Palakkad (CGPA 8.42/10, graduating June 2027). I like taking models past the notebook: testing them on data they haven't seen, then getting them to run on a server or a phone.

**Open to full-time ML roles from mid-2027.**

[Portfolio](https://parvpatel.me) · [LinkedIn](https://www.linkedin.com/in/parvptl/) · [LeetCode](https://leetcode.com/u/parv_ptl/) · [parv4careers@gmail.com](mailto:parv4careers@gmail.com)

## Selected work

### [FireWatch-AI](https://github.com/Parvptl/FireWatch_AI): fire and smoke detection for CCTV

At night, headlights and wet roads look like fire to a detector. Our team of three retrained YOLO26n in stages and cut false positives on 6,275 held-out traffic-camera images **from 17.9% to 0.27%**. An alarm needs three detections within four seconds, and the pipeline runs at about 9× real time on a 32-core CPU.

`PyTorch` `YOLO` `OpenCV` · [Report](https://github.com/Parvptl/FireWatch_AI/blob/main/report/REPORT.pdf)

### [DualForensics](https://github.com/Parvptl/deep-fake-detection): deepfake detection that shows its evidence

A video classifier that combines spatial and temporal features, built in a team of four. It reaches **0.979 AUC** on held-out FaceForensics++ videos. Each verdict comes with Grad-CAM heatmaps and per-frame scores, so you can see which regions and frames drove it.

`PyTorch` `EfficientNet` `Transformers` `FastAPI` `Docker` · [Live demo](https://deepfake.parvpatel.me)

### [Parkinson's motor subtype prediction](https://github.com/Parvptl/ppmi-subtype-progression)

Predicts a patient's motor subtype at their next clinic visit from earlier visits, using 1,080 patients from the PPMI study. A hidden Markov model with 14 parameters reaches **83.7% accuracy and 0.86 AUC** on unseen patients. B.Tech project with three co-authors, presented as a poster at the CARE Conference 2026.

`Python` `Statistical modelling` · [Poster](https://github.com/Parvptl/ppmi-subtype-progression/blob/main/poster/CARE-26-081.pdf)

### [Financial sentiment forecasting](https://github.com/Parvptl/Financial_Sentiment_Forecasting)

Fine-tuned DeBERTa-v3 to read sentiment per company in Indian financial news, with **92.5% accuracy** on 25,757 examples. We then tested whether that sentiment predicts returns, using strict chronological splits. It barely does: the best ROC-AUC was about 0.52. Joint work with Dev Mittal, advised by Dr. Abhinandan S P.

`PyTorch` `DeBERTa` `XGBoost` `LightGBM`

### More projects

- **[SHAP and LIME sensitivity](https://github.com/Parvptl/shap-lime-representation-sensitivity):** a controlled study of how binning one feature changes a model's explanations. Two-person project.
- **[VitalScan](https://github.com/Parvptl/vitalscan):** estimates pulse rate from a 30-second fingertip video taken on a phone. Research prototype.
- **[red_ppg](https://github.com/Parvptl/red_ppg):** ESP32 pulse oximeter firmware, with a monitoring website and an offline Android app. Research prototype.
- **[Max-Flow Hub](https://github.com/Parvptl/maxflow_visualizer):** step-by-step visualizer for three maximum-flow algorithms. [Live demo](https://flow.parvpatel.me)

## Experience

**Project Intern, IIT Palakkad (PranaSense)** · Apr 2026 – Present<br>
Building Hesor, an Android app that reads a PPG sensor over Bluetooth at 500 Hz and shows pulse rate, SpO₂, heart-rate variability and signal quality live. I moved the lab's existing blood-pressure classifier onto the phone, so it runs offline. The code is private.

**Advanced Engineering Hub Intern, Accenture** · May 2026 – Jul 2026<br>
Developed explainable ML workflows that score identity risk for an enterprise access-management product. Engineered risk features and benchmarked XGBoost and LightGBM.

## Highlights

- **Inter IIT Tech Meet 15.0:** silver medal, LPL Financial challenge
- **Inter IIT Tech Meet 14.0:** 4th nationally, Genuity IO challenge
- **Amazon ML Summer School 2026:** one of 3,000 selected from 134,421 applicants
- **Flipkart GRiD 8.0:** semi-finalist
- **The Integral Cup:** convener; led a 10-person team running a national contest for 2,000+ participants

## Tools

**Languages:** Python, SQL, Java, TypeScript<br>
**ML:** PyTorch, scikit-learn, XGBoost, LightGBM, OpenCV, Hugging Face Transformers<br>
**Shipping:** FastAPI, Docker, React Native, PostgreSQL, Git
