# ThermoFace AI - Sistema de Detección de Temperatura Corporal con Reconocimiento Facial

Sistema de inteligencia artificial que identifica estudiantes mediante reconocimiento facial y predice su temperatura corporal en tiempo real, generando reportes médicos automáticos.

---

## Descripción

ThermoFace AI es un sistema completo de monitoreo sanitario que combina **Computer Vision**, **Deep Learning** y **NLP** para:

1. **Identificar** personas mediante reconocimiento facial (face_recognition + dlib)
2. **Predecir** temperatura corporal usando una red neuronal entrenada con encodings faciales
3. **Comparar** temperaturas entre individuos en tiempo real (Batalla de Temperaturas)
4. **Generar** reportes médicos automáticos en lenguaje natural (spaCy)
5. **Clasificar** el estado de salud: Normal, Febrícula, Fiebre o Hipotermia

---

## Arquitectura del Sistema

```
Cámara/Webcam
     │
     ▼
Face Recognition (dlib) ──► Identificación del estudiante
     │
     ▼
Red Neuronal (Keras)    ──► Predicción de temperatura
     │
     ▼
Sistema de Alertas      ──► Clasificación médica
     │
     ▼
Generador de Reportes   ──► Reporte en lenguaje natural (spaCy)
```

---

## Resultados del Modelo

### Arquitectura de la Red Neuronal

| Capa | Neuronas | Activación | Otros |
|------|----------|------------|-------|
| Dense 1 | 128 | ReLU | Input: 128 (encoding facial) |
| Dropout | - | - | 30% |
| Dense 2 | 64 | ReLU | - |
| Dense 3 | 1 | Linear | Output: temperatura |

### Configuración de Entrenamiento

| Parámetro | Valor |
|-----------|-------|
| Optimizer | Adam |
| Loss | MSE (Mean Squared Error) |
| Épocas | 50 |
| Batch Size | 16 |
| Validación | 80% Train / 20% Test |
| Random State | 42 |

### Métricas de Evaluación

| Métrica | Valor |
|---------|-------|
| MAE (Error Absoluto Medio) | ~0.68°C |
| RMSE (Raíz del Error Cuadrático) | ~0.87°C |

---

## Dataset

| Parámetro | Valor |
|-----------|-------|
| Total de imágenes | ~280+ |
| Estudiantes | 18 |
| Temperaturas | Rango 35.0°C - 38.0°C |
| Formato | JPG/PNG |
| Resolución | Variable |

### Estructura de datos:

```
Examen PLN/
├── 1 ASTUDILLO AVILA ANDRES RICARDO/
│   ├── 36,5/
│   │   ├── foto1.jpg
│   │   ├── foto2.jpg
│   │   └── ...
│   └── 37,0/
│       └── ...
├── 2 BAILON VERA GUADALUPE ELIZABETH/
│   └── ...
├── 3 FLORES ZAMBRANO ERICK REINALDO/
│   └── ...
└── ... (18 estudiantes)
```

---

## Funcionalidades

### 1. Reconocimiento Facial
- Detección de rostros con `face_recognition` (basado en dlib)
- Encoding facial de 128 dimensiones
- Comparación por distancia euclidiana

### 2. Predicción de Temperatura
- Red neuronal densa (fully connected)
- Input: encoding facial (128 features)
- Output: temperatura corporal en °C

### 3. Batalla de Temperaturas
- Panel visual comparativo entre el usuario y compañeros
- Fotos reales de cada estudiante
- Temperaturas reales vs predichas
- Gráfico de barras horizontales con código de colores

### 4. Reporte Médico Automático
- Generación de texto en lenguaje natural con spaCy
- Clasificación médica automática
- Recomendaciones según el diagnóstico

### 5. Verificación de Identidad
- El sistema verifica si la persona frente a la cámara es el estudiante registrado
- Muestra mensaje claro si la persona NO corresponde

---

## Tecnologías

| Tecnología | Uso |
|------------|-----|
| Python 3.x | Lenguaje principal |
| TensorFlow/Keras | Red neuronal para predicción |
| face_recognition | Reconocimiento facial |
| OpenCV | Procesamiento de imágenes |
| scikit-learn | Métricas de evaluación |
| spaCy | Procesamiento de lenguaje natural |
| Matplotlib | Visualizaciones |
| Pandas | Manejo de datos |
| NumPy | Operaciones numéricas |
| Google Colab | Entorno de ejecución |

---

## Instalación y Ejecución

### Requisitos

```bash
pip install opencv-python face_recognition tensorflow scikit-learn numpy pandas matplotlib spacy
python -m spacy download es_core_news_sm
```

### Ejecución en Google Colab

1. Subir el notebook `Sistema_Temperatura_Erick_Flores_FINAL.ipynb` a Google Colab
2. Modificar la variable `BASE_PATH` con la ruta de la carpeta compartida
3. Ejecutar todas las celdas en orden
4. Permitir acceso a la cámara cuando se solicite

---

## Estructura del Proyecto

```
EXAMEN_PLN/
├── Sistema_Temperatura_Erick_Flores_FINAL.ipynb   # Notebook principal
├── README.md                                       # Documentación
├── LICENSE                                         # Licencia MIT
└── CITATION.cff                                    # Para citas académicas
```

---

## Capturas del Sistema

### Panel Comparativo (Batalla de Temperaturas)
El sistema muestra un panel visual con la foto del usuario vs compañeros, incluyendo temperaturas reales y predichas.

### Reporte Médico
El sistema genera un reporte en lenguaje natural con diagnóstico automático (Normal, Febrícula, Fiebre, Hipotermia).

### Métricas de Evaluación
Gráficos de predicciones vs valores reales y distribución de errores.

---

## Autor

**Erick Reinaldo Flores Zambrano**  
Universidad de Guayaquil  
Universidad Técnica de Manabí

- GitHub: [github.com/erick007bon](https://github.com/erick007bon)
- LinkedIn: [Erick Flores Zambrano](https://www.linkedin.com/in/erick-flores-zambrano/)

---

## Licencia

Este proyecto está bajo la Licencia MIT con atribución obligatoria. Ver [LICENSE](LICENSE) para más detalles.

---

## Cómo citar

```
Flores Zambrano, E. R. (2026). ThermoFace AI - Sistema de Detección de Temperatura 
Corporal con Reconocimiento Facial. GitHub. https://github.com/erick007bon/thermoface-ai
```
