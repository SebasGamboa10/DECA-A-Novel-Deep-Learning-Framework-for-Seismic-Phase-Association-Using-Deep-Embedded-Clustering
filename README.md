# DECA: A Novel Deep Learning Framework for Seismic Phase Association Using Deep Embedded Clustering

Seismological monitoring systems face persistent challenges in accurately **associating seismic phases**, a critical step for robust automated event detection. Traditional techniques, predominantly reliant on arrival times, often struggle with misassociations, especially in tectonically complex or densely instrumented regions.  

With the recent advances in **artificial intelligence** and the availability of highly precise seismic instrumentation, new opportunities have emerged to improve both the **quality of seismic catalogs** and the **automation of their generation**.  

**DECA (Deep Embedded Clustering for Association)** proposes a new approach to address this challenge by leveraging **deep representation learning** and **unsupervised clustering**.  

---

## 🔹 Problem

While automatic event detection has significantly improved in recent years (e.g., EQTransformer, PhaseNet), the task of **phase association across multiple stations** remains an open challenge.  
The goal is to cluster waveform-based detections recorded at different stations and associate them with their corresponding seismic events.

---

## 🔹 Proposed Solution

DECA is based on a **Deep Embedded Clustering (DEC)** architecture that integrates feature extraction and clustering in a unified framework.  
Instead of the traditional **K-Means** used in DEC, DECA employs **HDBSCAN**, which:  
- Automatically determines the number of clusters.  
- Handles noise robustly.  
- Adapts better to the variability of seismic signals.  

This makes DECA particularly well-suited for seismic applications, where the number of events is unknown a priori.  

---

## 🔹 Model Architecture

The DECA architecture combines **convolutional encoders** for waveform feature extraction, a **latent representation layer**, and a **clustering module** optimized with HDBSCAN.  
The decoder allows reconstruction during training, encouraging the latent space to capture meaningful signal patterns.

![DECA Model Architecture](DECA_Diagram.png)

---

## 🔹 Features

- **Unsupervised clustering** of seismic detections.  
- **PyTorch implementation** for training and inference.  
- **HDBSCAN integration** for variable cluster discovery.  
- Trained on **Costa Rican seismic data** (~1157 picks across multiple stations, ~3471 waveforms).  
- Capable of improving **low-magnitude event detection** in automatic catalogs.  

---

## 🔹 Repository Structure

- `DECA/` → Important files and utilities.  
- `DECA-Training.ipynb` → Notebook to train the DEC model.  
- `DECA_model.pth` → Pre-trained model weights.  
- `DECA-Associator-Paper_Results.ipynb` → Notebook with experiments and paper results.  
- `DECA_Diagram.png` → Model architecture diagram.  
- `LICENSE` → License for use and distribution.  
- `README.md` → Project documentation (this file).  

---

## 🔹 Citation

If you use this repository in your research, please cite:  

*Gamboa-Chacón, S. et al. (2025). "DECA: A Novel Deep Learning Framework for Seismic Phase Association Using Deep Embedded Clustering."*  

---

DECA aims to enhance **automatic seismic catalogs** by enabling robust clustering of seismic detections, ultimately improving the identification of seismic events in complex tectonic regions.  
