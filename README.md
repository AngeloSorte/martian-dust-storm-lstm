# Martian Dust Storm Prediction – LSTM + Geospatial

This project predicts dust storms on Mars using a Long Short-Term Memory (LSTM) neural network and geospatial heatmap visualization.

## Project Overview
The model is trained on simulated Mars weather data (wind speed and atmospheric pressure) inspired by NASA's InSight lander and Mars Reconnaissance Orbiter (MRO). The goal is to forecast wind speed as a proxy for dust storm intensity and visualize likely affected areas on a simple Mars grid.

## Features
- Simulated Mars weather data generation
- Data normalization and sequence preparation
- LSTM model for time series forecasting
- Validation and visualization of predicted wind speeds
- Geospatial heatmap for dust storm intensity

## Motivation
Dust storms on Mars can impact rover operations, scientific instruments, and future human missions. Predicting these events is crucial for mission planning and safety.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

## Notes
The project currently uses **simulated data** for reproducibility. It is designed to be easily extended to real NASA datasets in the future.

## Author
Angelo Sorte
