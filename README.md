# CHAKSHU-VYUHA – The Collapse Predictor

**AI-enabled Mine Subsidence Monitoring, Prediction and Early Warning System**

![Project](https://img.shields.io/badge/Smart%20India%20Hackathon-2026-blue)
![Domain](https://img.shields.io/badge/Domain-Smart%20Automation-purple)
![PS ID](https://img.shields.io/badge/Problem%20Statement-26025-green)

## Overview

CHAKSHU-VYUHA is a proposed AI-enabled, low-cost, real-time mine subsidence monitoring and early warning system for underground coal mines in India.

The project aims to identify early signs of ground instability, analyze changing underground conditions, predict subsidence risk, and provide timely warnings to mine authorities, workers, and nearby communities.

**Smart India Hackathon 2026**  
**Problem Statement ID:** SIH26025  
**Organization:** Ministry of Coal  
**Department:** Coal India Limited  
**Domain:** Smart Automation

## Problem Statement

Underground coal mining can cause ground movement and land subsidence, potentially threatening mine workers, nearby residents, infrastructure, and the environment.

Conventional periodic monitoring may not provide continuous information or sufficient advance warning. An affordable, scalable monitoring approach is therefore needed.

## Proposed Solution

CHAKSHU-VYUHA proposes a wireless sensor network with two types of monitoring nodes:

- **S-Nodes:** Low-cost sensor nodes for monitoring ground tilt, vibration, and location.
- **G-Nodes:** Strategically placed geophone-equipped nodes for capturing seismic information.

The collected readings are transmitted through a LoRa-based TDMA mesh network to a central gateway and cloud data layer. An AI/ML pipeline analyzes the information to estimate subsidence risk.

## System Architecture

1. **Ground monitoring:** S-Nodes and G-Nodes collect sensor readings.
2. **Wireless communication:** LoRa-based TDMA mesh transfers data across the monitoring network.
3. **Data aggregation:** A central hub/gateway collects the readings.
4. **Cloud storage:** Data is stored in a centralized cloud layer.
5. **Event classification:** 1D-CNN classifies vibration patterns, including distinguishing blasting-related events from subsidence-related patterns.
6. **Temporal analysis:** LSTM analyzes changes and trends over time.
7. **Risk prediction:** XGBoost estimates the subsidence-risk level or probability.
8. **Cross-validation:** Planned SBAS-InSAR satellite data provides an additional large-area perspective.
9. **Dashboard and alerts:** Monitoring information and significant risk alerts are presented to relevant users.

## Technology Stack

| Area | Proposed technologies |
|---|---|
| Embedded system | ESP32 |
| Sensors | In-place inclinometer, vibration sensor, geophone |
| Positioning | GPS/GNSS |
| Communication | LoRa, TDMA mesh |
| AI / Deep Learning | 1D-CNN, LSTM |
| Machine Learning | XGBoost |
| Cloud | Cloud-based data storage and processing |
| Remote sensing | SBAS-InSAR |
| Interface | Monitoring dashboard |

## Key Innovations

### 1. Hybrid G-Node and S-Node Architecture
A combination of strategically placed geophone-based G-Nodes and a larger number of low-cost S-Nodes is proposed to balance monitoring coverage and deployment cost.

### 2. Connected AI/ML Pipeline
The proposed pipeline combines:
- 1D-CNN for vibration/event classification.
- LSTM for temporal pattern analysis.
- XGBoost for subsidence-risk prediction.

### 3. LoRa-Based TDMA Mesh
A wireless communication approach intended to support data transfer across distributed monitoring nodes.

### 4. Satellite-Assisted Cross-Validation
SBAS-InSAR data is planned as an additional validation layer for the ground-monitoring system.

## Expected Impact

- Earlier identification of possible ground instability.
- Improved safety awareness for mine workers.
- Timely alerts for mine authorities and nearby communities.
- A potentially affordable and scalable monitoring approach.
- Better understanding of ground movement through combined sensor and satellite information.

## Project Status

This repository documents the proposed project architecture, methodology, technologies, and intended impact. The descriptions of planned components and models should not be interpreted as verified deployment or measured performance.

## Live Demo

[View CHAKSHU-VYUHA Demo](https://chakshuvyuha.vercel.app/)

## Project Reference

Smart India Hackathon 2026 – Problem Statement ID 26025  
Ministry of Coal | Coal India Limited

---

**CHAKSHU-VYUHA – Towards safer underground coal mining through intelligent monitoring and early warning.**
