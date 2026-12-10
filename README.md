# PanKira AI

Predicción de demanda diaria para la panadería **PANKIRA**. La app sugiere cuántas unidades de cada tipo de pan hornear según el **día de la semana** y el **clima**, y recomienda ofertas cuando la demanda proyectada cae frente al promedio histórico.

Proyecto de la materia **Simulación Informática** (vertiente de uso interno de la IA).

## Tipos de pan

Canilla, francés, colombiano, sobao, dulce, de coco y de arequipe. Cada uno tiene su propio modelo entrenado en `models/`.

## Cómo funciona

1. `main.py` abre una GUI en CustomTkinter donde se elige día, clima y tipo de pan.
2. Cada tipo de pan usa un modelo Keras entrenado con un dataset simulado de un año de ventas.
3. `analisis_ofertas.py` compara la predicción con el promedio histórico y `interpretar_ofertas.py` la convierte en recomendaciones.
4. `menu.py` centraliza la navegación de la app.

## Stack

- Python 3
- TensorFlow / Keras
- scikit-learn, pandas, joblib
- CustomTkinter
- Matplotlib

## Estructura

```
main.py               # punto de entrada de la GUI
menu.py               # menú principal
entrenar_y_guardar.py # entrena y guarda un modelo por tipo de pan
analisis_ofertas.py   # compara predicción vs histórico
interpretar_ofertas.py# traduce el análisis a recomendaciones
models/               # modelos .keras y escaladores
pankira.csv           # dataset simulado
assets/
requirements.txt
```

## Instalación

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

TensorFlow es una dependencia pesada; en Windows conviene usar Python 3.10–3.12.

## Ejecución

```bash
python main.py
```

Para reentrenar los modelos:

```bash
python entrenar_y_guardar.py
```

## Notas

- El dataset es simulado, así que las predicciones ilustran el flujo, no ventas reales.
- Los modelos entrenados se versionan en `models/`; puedes reemplazarlos sin tocar el código.
- La recomendación de ofertas solo aparece cuando la predicción está por debajo del promedio histórico.
