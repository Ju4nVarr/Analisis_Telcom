# Análisis Telcom – Proyecto final Sprint 6

Este repositorio contiene el análisis del proyecto final del Sprint 6 de la empresa Telcom.

El dataset `plans` incluye 2 registros , el dataset `users` incluye 4000 registros únicos de usuarios y el dataset `usage` cuenta con 40.000 registros donde se diferencia entre mensajes de texto y llamadas por cada usuario según fecha, la fecha de corte del análisis es 2024. Los datasets cuentan con valores faltantes, sentinels, outliers y problemas de calidad diseñados para simular datos reales. 

## 📂 Contenido del repositorio

- `notebooks/sprint7-final-project telecom-analysis.ipynb`
  → Notebook principal con limpieza,distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1TSVH-4-cUdRE4TFzmXzt00rkidJOKF1R?usp=sharing)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `sprint7-final-project telecom-analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Construir un pipeline de limpieza reproducible
- Analizar comportamientos, distribuciones y outliers
- Generar insights para el equipo Telcom
