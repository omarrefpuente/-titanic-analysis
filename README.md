---
output:
  pdf_document: default
  html_document: default
---
# Análisis Exploratorio de Datos del Titanic (EDA) 🚢

Este repositorio contiene el proyecto colaborativo de **Análisis Exploratorio de Datos (EDA) y Preprocesamiento** aplicado al famoso dataset del Titanic (`train.csv` de Kaggle).

El objetivo principal es identificar y analizar los patrones sociodemográficos y socioeconómicos que influyeron en la probabilidad de supervivencia de los pasajeros.

---

## 📁 Estructura del Repositorio

```text
.
├── TITANIC_ANALISIS.ipynb  # Cuaderno Jupyter con el análisis completo y preprocesamiento
├── train.csv               # Dataset original de pasajeros (891 registros, 12 columnas)
├── requirements.txt        # Librerías de Python requeridas para ejecutar el proyecto
├── .gitignore              # Archivos y carpetas excluidos del control de versiones
└── README.md               # Documentación general del proyecto
```

---

## 📊 Resumen del Proyecto y Metodología

El cuaderno [`TITANIC_ANALISIS.ipynb`](./TITANIC_ANALISIS.ipynb) abarca las siguientes fases:

1. **Introducción y Definición de Variables:**
   - Clasificación de 12 variables (cualitativas y cuantitativas).
   - Variable objetivo: `Survived` (0 = No sobrevivió, 1 = Sobrevivió).

2. **Auditoría y Limpieza de Datos:**
   - Verificación de duplicados (0 duplicados exactos).
   - Imputación de nulos:
     - `Embarked`: Imputado mediante la moda (0.22% de valores nulos).
     - `Age`: Imputación condicionada por la mediana según sexo y clase (`Sex`, `Pclass`).
     - `Cabin`: Transformación a variable binaria `Tine_Cabina` indicando presencia de registro (77.1% nulos).

3. **Ingeniería de Características (Feature Engineering):**
   - `Tamano_Familia`: Suma de familiares a bordo (`SibSp` + `Parch` + 1).
   - `Solo`: Indicador binario si el pasajero viajaba sin acompañantes.
   - `Grupo_Edad`: Categorización en rangos (`Niño`, `Adolescente`, `Adulto`, `Adulto Mayor`).

4. **Tratamiento de Outliers y Normalización:**
   - Detección de atípicos en `Age` y `Fare` mediante Rango Intercuartílico (IQR).
   - Transformación logarítmica (`np.log1p`) aplicada a `Fare` para corregir la asimetría positiva.
   - Escalado y estandarización (`StandardScaler`, `MinMaxScaler`) listos para modelado.

---

## 🚀 Guía de Instalación y Trabajo Colaborativo

Para que todos los miembros del equipo puedan trabajar de manera consistente:

### 1. Clonar el repositorio
```bash
git clone <URL_DEL_REPOSITORIO>
cd Fundamentos_analisis_datos
```

### 2. Crear y activar un entorno virtual
**En macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**En Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instalar dependencias
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Ejecutar el cuaderno Jupyter
```bash
jupyter notebook TITANIC_ANALISIS.ipynb
```
O bien abre el archivo `.ipynb` directamente desde **VS Code** u otro IDE con soporte para Jupyter.

---

## 🤝 Flujo de Trabajo para Colaboradores (Git Workflow)

1. **Obtener los últimos cambios:**
   ```bash
   git pull origin main
   ```
2. **Crear una rama para tu contribución:**
   ```bash
   git checkout -b feature/nombre-de-tu-rama
   ```
3. **Guardar y commitear tus cambios:**
   ```bash
   git add .
   git commit -m "Descripción clara del avance o corrección"
   ```
4. **Subir tu rama y solicitar revisión:**
   ```bash
   git push origin feature/nombre-de-tu-rama
   ```

---
*Desarrollado para la materia de Fundamentos de Análisis de Datos.*
