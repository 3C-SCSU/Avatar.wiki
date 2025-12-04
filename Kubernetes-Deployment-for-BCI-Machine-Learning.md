**Author:** Simon Kuforiji  
**Email:** simonkuforiji@gmail.com

## **Overview**

This project implements a scalable Kubernetes-based infrastructure to support machine-learning research for the Avatar Brain-Computer Interface (BCI) Project at St. Cloud State University.
The system provides shared GPU/CPU resources, centralized datasets, and browser-based JupyterHub access for training EEG-based deep learning models.

---

## **Why This Was Needed**

BCI deep learning workloads are computationally expensive, and most contributors lacked access to high-performance GPUs.
Training on CPUs was slow (15+ minutes per run) and inconsistent, limiting experimentation and collaboration.
EEG datasets were also stored separately by each researcher, making results difficult to reproduce.

---

## **What This Deployment Includes**

### **Kubernetes Cluster**

* 1 GPU master node (NVIDIA RTX 4070, 125 GB RAM)
* 2 CPU worker nodes
* NVIDIA device plugin for GPU scheduling
* Calico networking + containerd runtime
#### Note: The full Kubernetes setup guide for the lab can be obtained upon request from the BCI lab.

### **JupyterHub**

* Multi-user Jupyter Notebook environment
* CPU and GPU profile selection
* Automatic pod creation per user
* Isolation of user environments through KubeSpawner

### **Centralized Storage (NFS)**

* Shared read-only EEG dataset for all users
* Persistent home directories mounted for each notebook pod
* Data persists across logout, pod deletion, and restarts

---

## **Key Results**

GPU acceleration significantly improved training speed:

| Device  | Avg Time (s) | Avg Accuracy (%) |
| ------- | ------------ | ---------------- |
| **CPU** | ~1036 sec    | ~99.2%           |
| **GPU** | ~287 sec     | ~98.8%           |

This represents **~3.6× faster training** with nearly identical accuracy.
System tests for usability, persistence, and GPU availability all passed.

---

## **Impact**

The deployment enables:

* Faster and more reliable deep learning experimentation
* A consistent, shared dataset for all researchers
* Easy browser-based access from any lab computer
* Reproducible ML workflows across the team

This infrastructure removes hardware barriers and accelerates BCI research at SCSU.

---

## **Presentation and Demo**
[![Video Presentation and Demo](https://img.youtube.com/vi/zONppmjjC2o/0.jpg)](https://youtu.be/zONppmjjC2o)

Original Author: Simon Kuforiji

---

## **Future Improvements**

* Add more GPU nodes for concurrent workloads
* Automatically delete unused NFS allocations of users
* Implement autoscaling and improved scheduling
* Integrate SSO authentication
* Expand the platform to support additional AI/ML projects at SCSU
