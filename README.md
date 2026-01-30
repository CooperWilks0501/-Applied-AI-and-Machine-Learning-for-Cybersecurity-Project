# -Applied-AI-and-Machine-Learning-for-Cybersecurity-Project
Applied AI and Machine Learning for Cybersecurity Class Project: Overall class project for ITEC590, Machine learning integration within networking. Specifically, the study on volumetric networking attacks.

🚨 Volumetric DDoS Detection Using Machine Learning

This project explores the detection of volumetric Distributed Denial-of-Service (DDoS) attacks using machine learning techniques applied to network traffic data. Volumetric DDoS attacks aim to overwhelm a target’s bandwidth or network resources by flooding it with massive amounts of traffic, ultimately degrading or denying service availability.

The goal of this project is to identify abnormal traffic patterns that distinguish attack behavior from normal network activity and enable early detection before full service disruption occurs.

🔍 Project Overview

This project focuses on:

Analyzing network traffic behavior during volumetric DDoS attacks

Extracting flow-based features from packet capture (PCAP) data

Using machine learning to perform anomaly detection on traffic patterns

Traffic is analyzed over fixed time windows to capture sudden spikes in volume, packet rates, and flow diversity that are characteristic of volumetric attacks.

📊 Selected Features

The machine learning model is built using the following key features:

📦 Packets per Time Window — detects sudden traffic floods

💾 Bytes per Time Window — captures bandwidth saturation

🌍 Unique Source IP Count — reflects distributed botnet behavior

📐 Average Packet Size — highlights abnormal traffic uniformity

🔁 Flow Creation Rate — identifies rapid connection generation

These features are chosen because they are computationally efficient, interpretable, and well-suited for detecting large-scale traffic anomalies.

🛠️ Tools & Technologies

Zeek — network traffic analysis and feature extraction

PCAP files — raw network traffic data

Python / ML libraries — model training and evaluation

Public datasets — realistic benign and attack traffic

📁 Datasets

This project uses publicly available cybersecurity datasets:

CIC-DDoS2019 — Canadian Institute for Cybersecurity

CAIDA DDoS Attack 2007 — Center for Applied Internet Data Analysis

These datasets provide real and synthetic traffic traces suitable for volumetric DDoS analysis.

🎯 Learning Objectives

Understand the behavior of volumetric DDoS attacks

Apply feature engineering to network security problems

Use machine learning for anomaly detection

Bridge theory with practical traffic analysis

⚠️ Disclaimer

This project is for educational and research purposes only. All datasets used are publicly available and ethically sourced. No attacks are performed against real systems.
