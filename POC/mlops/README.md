# MLOps PoC – Machine Learning en producción

## 1. Descripción

Prueba de concepto de una arquitectura MLOps que integra diferentes tecnologías para automatizar el ciclo de vida de un modelo de Machine Learning.

## 2. Objetivo

Construir un flujo reproducible que permita preparar datos, entrenar modelos, ejecutar predicciones, almacenar artefactos y persistir resultados.

## 3. Tecnologías

- Docker y Docker Compose.
- Python.
- Scikit-learn.
- FastAPI.
- Apache Airflow.
- MinIO.
- PostgreSQL.
- pgAdmin.

## 4. Arquitectura

La aplicación estará organizada mediante servicios independientes desplegados en contenedores Docker.

## 5. Dataset

Utilizaremos inicialmente Iris de Scikit-learn para desarrollar un problema de clasificación supervisada.

## 6. Flujo de ejecución

1. Preparación de datos.
2. Entrenamiento del modelo.
3. Evaluación.
4. Almacenamiento del modelo en MinIO.
5. Publicación de la API de inferencia.
6. Ejecución de predicciones.
7. Persistencia de resultados en PostgreSQL.
8. Orquestación mediante Airflow.
