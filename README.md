# Predicción de un sistema depredador–presa: NN frente a PINN

Proyecto final de **Fundamentos de Ciencias de Sistemas**.

Se predicen las poblaciones de presas y depredadores del modelo de Rosenzweig–MacArthur a partir de pocas observaciones con ruido, comparando una red neuronal convencional (NN) con una red neuronal informada por la física (PINN).

## Contenido

| Archivo | Descripción |
|---|---|
| `Proyecto_final_NN_vs_PINN.ipynb` | Código completo: sistema, datos, redes, entrenamiento y los cinco experimentos |
| `requirements.txt` | Librerías necesarias |

## Cómo ejecutarlo

**En Google Colab:** abrir el cuaderno y usar *Entorno de ejecución → Ejecutar todas*. Tarda unos 10 minutos en CPU.

**En un computador:**

```bash
pip install -r requirements.txt
jupyter notebook Proyecto_final_NN_vs_PINN.ipynb
```

La semilla es fija (`SEMILLA = 0`), así que los errores reportados se reproducen. Los tiempos de entrenamiento dependen del equipo.

## Resultados principales (N = 20)

| Modelo | Error en interpolación | Error en extrapolación |
|---|---|---|
| NN | 1.3 % | 32.0 % (presas), 3.9 % (depredadores) |
| PINN, colocación en [0, T] | 0.2–0.4 % | 0.7–1.2 % |
| PINN, colocación en [0, T/2] | 0.03–0.05 % | 13.5–18.4 % |
