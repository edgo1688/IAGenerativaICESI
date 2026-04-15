# Taller Práctico #1: Optimización de la Atención al Cliente con IA Generativa

## Caso de Estudio: EcoMarket

**EcoMarket** es una empresa de e-commerce de productos sostenibles que busca acelerar y mejorar la calidad de las respuestas en su servicio de atención al cliente mediante IA generativa.

**Problema:** Tiempo de respuesta promedio de 24 horas, con el 80% de consultas repetitivas (estado de pedido, devoluciones, características de producto) y el 20% de consultas complejas que requieren atención humana.

---

## Estructura del Proyecto

```
IAGenerativaICESI/
├── README.md                              ← Este archivo
├── requirements.txt                       ← Dependencias de Python
├── .env.example                           ← Template para la API key de Groq
├── .gitignore                             ← Archivos ignorados por git
│
├── fase1_seleccion_modelo.md              ← Fase 1: Selección y justificación del modelo
├── fase2_evaluacion_riesgos.md            ← Fase 2: Fortalezas, limitaciones y riesgos éticos
│
├── data/
│   ├── pedidos.json                       ← Base de datos simulada de 12 pedidos
│   ├── productos.json                     ← Catálogo de 15 productos EcoMarket
│   └── politicas_devolucion.md            ← Políticas de devolución de EcoMarket
│
└── notebooks/
    ├── ejercicio1_estado_pedido.ipynb      ← Ejercicio 1: Prompts de estado de pedido
    └── ejercicio2_devolucion.ipynb         ← Ejercicio 2: Prompts de devolución de producto
```

---

## Fases del Proyecto

### Fase 1: Selección y Justificación del Modelo
📄 [`fase1_seleccion_modelo.md`](fase1_seleccion_modelo.md)

- Modelo propuesto: **Arquitectura híbrida RAG (Retrieval-Augmented Generation) con LLM (Gemini/GPT-4)**
- Justificación basada en costo, escalabilidad, facilidad de integración y calidad
- Diagrama de arquitectura completo
- Comparación con alternativas (chatbot de reglas, LLM sin RAG, fine-tuning puro)

### Fase 2: Evaluación de Fortalezas, Limitaciones y Riesgos Éticos
📄 [`fase2_evaluacion_riesgos.md`](fase2_evaluacion_riesgos.md)

- Fortalezas: reducción de tiempo de respuesta, disponibilidad 24/7, consistencia
- Limitaciones: casos complejos, dependencia de calidad de datos, contexto cultural
- Riesgos éticos: alucinaciones, sesgo, privacidad, impacto laboral, transparencia
- Matriz de riesgos con probabilidad, impacto y mitigación

### Fase 3: Ingeniería de Prompts
📓 [`notebooks/ejercicio1_estado_pedido.ipynb`](notebooks/ejercicio1_estado_pedido.ipynb) — Estado de Pedido
📓 [`notebooks/ejercicio2_devolucion.ipynb`](notebooks/ejercicio2_devolucion.ipynb) — Devolución de Producto

Notebooks ejecutables que demuestran el impacto de la ingeniería de prompts usando **Groq — Llama 3.3 70B (free tier)**.

---

## Cómo Ejecutar

### Requisitos
- Python 3.10 o superior
- Una API key de Groq (gratuita)

### Paso 1: Clonar el repositorio
```bash
git clone <url-del-repositorio>
cd IAGenerativaICESI
```

### Paso 2: Crear entorno virtual e instalar dependencias
```bash
python -m venv venv
source venv/bin/activate      # En macOS/Linux
# venv\Scripts\activate       # En Windows

pip install -r requirements.txt
```

### Paso 3: Configurar la API key
1. Obtén tu API key gratuita en: https://console.groq.com/keys
2. Crea un archivo `.env` en la raíz del proyecto:
```bash
cp .env.example .env
```
3. Edita `.env` y reemplaza `tu_api_key_aqui` con tu clave real.

### Paso 4: Ejecutar los notebooks
```bash
jupyter notebook
```
Abre los notebooks en la carpeta `notebooks/` y ejecuta las celdas en orden.

---

## Modelo Utilizado en Fase 3

**Llama 3.3 70B vía Groq** (free tier) — Modelo de lenguaje grande de Meta ejecutado en la infraestructura de Groq con inferencia ultrarrápida. Se eligió Groq por su generoso free tier (30 req/min, 14,400 req/día) y para demostrar que las técnicas de ingeniería de prompts son efectivas independientemente del modelo utilizado.

---

## Tecnologías

- **Python 3** — Lenguaje de programación
- **Jupyter Notebooks** — Entorno interactivo para los ejercicios de prompts
- **Groq API (Llama 3.3 70B)** — Modelo de IA generativa (free tier)
- **python-dotenv** — Gestión de variables de entorno
