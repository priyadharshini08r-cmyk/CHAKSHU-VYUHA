# CHAKSHU-VYUHA
### Intelligent Mine Subsidence Monitoring and Risk Prediction System

## Overview

CHAKSHU-VYUHA is an AI and IoT-based engineering project focused on monitoring underground mine conditions and identifying potential ground instability.

The system combines remote sensing, sensor-based monitoring, wireless communication and machine learning techniques to analyze subsidence-related indicators and support early risk identification.

## Problem

Underground mining activities can cause changes in geological conditions and ground stability. Detecting these changes at an early stage is challenging, particularly across large mining areas.

A monitoring approach that combines multiple data sources and intelligent analysis can support better assessment of potential subsidence risks.

## Proposed Approach

CHAKSHU-VYUHA integrates the following technologies:

- Satellite-based observation for surface deformation analysis.
- Thermal data analysis for identifying temperature variations.
- IoT sensors for monitoring physical changes.
- Wireless communication for transmitting sensor observations.
- Machine learning for anomaly detection and risk classification.

## Technical Architecture

### 1. Remote Sensing Analysis
- Sentinel-1 SAR data.
- SBAS-InSAR-based surface deformation analysis.
- ASTER Land Surface Temperature data.
- Split-window thermal analysis.

### 2. IoT Monitoring
- ESP32 microcontroller.
- MPU6050 motion sensor.
- Conductive sensing elements.
- RA-02 LoRa communication module.

### 3. Machine Learning
- Random Forest for risk classification.
- Isolation Forest for anomaly detection.
- Sensor and observation data analysis.

### 4. Data Visualization and Alerts
- Monitoring dashboard.
- Sensor data visualization.
- Abnormal-condition identification.
- Risk-level notifications.

## System Workflow

1. Collect satellite, thermal and sensor observations.
2. Process and analyze the collected data.
3. Identify unusual patterns and deformation indicators.
4. Apply machine learning techniques for risk assessment.
5. Present monitoring results and potential warning indicators.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Remote Sensing | Sentinel-1, ASTER |
| IoT | ESP32 |
| Sensors | MPU6050 |
| Communication | LoRa RA-02 |
| Data Analysis | NumPy, Pandas |
| Visualization | Python visualization tools |

## Key Objectives

- Identify potential indicators of mine subsidence.
- Analyze surface deformation and thermal variations.
- Monitor physical changes using IoT sensors.
- Detect abnormal patterns using machine learning.
- Support early identification of potential mining risks.

## Project Status

Under development.

Individual modules, integration results, testing and validation will be documented as development progresses.

## Future Scope

- Integration of additional monitoring sensors.
- Improved machine learning models.
- Extended geospatial analysis.
- Enhanced monitoring and alert interfaces.
- Experimental validation using collected data.

## Disclaimer

CHAKSHU-VYUHA is an engineering research and development project. Its outputs are intended to support risk monitoring and assessment, not replace certified mine safety systems or professional safety decisions.
