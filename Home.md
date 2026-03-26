# Análisis de Rendimiento con OpenMP para Integración Numérica

## Objetivo

Determinar el número óptimo de threads para el cálculo de una integral numérica utilizando OpenMP, analizando el tiempo de ejecución y el comportamiento del sistema.

---

## Descripción del Problema

Se implementó un programa en C que aproxima el valor de π mediante integración numérica:

π = ∫₀¹ (4 / (1 + x²)) dx

El cálculo se paralelizó usando OpenMP, distribuyendo el trabajo entre múltiples threads.

---

## Especificaciones del Equipo

| Característica         | Detalle                          |
|----------------------|----------------------------------|
| Procesador           |                                  |
| Número de cores      |                                  |
| Threads lógicos      |                                  |
| Frecuencia de reloj  |                                  |
| RAM                  |                                  |
| Sistema operativo    |                                  |

---

## Metodología

1. Se implementó el cálculo de π mediante integración numérica.
2. Se utilizó OpenMP para paralelizar el cálculo.
3. Se ejecutó el programa variando el número de threads.
4. Se midió el tiempo de ejecución con `omp_get_wtime()`.
5. Se registró el uso de CPU mediante el monitor del sistema.
6. Se analizaron los resultados para determinar el número óptimo de threads.

---

## Resultados Experimentales

<img width="595" height="364" alt="image" src="https://github.com/user-attachments/assets/1e27e8cf-9e66-4935-9534-76dd78ee0770" />

### Fórmulas utilizadas

- Speedup = T1 / Tn  
- Eficiencia = Speedup / n  

---

## Análisis de Resultados

- Al incrementar el número de threads, el tiempo de ejecución disminuye significativamente al inicio.
- Después de cierto número de threads, la mejora se reduce o incluso empeora.
- Esto ocurre debido a:
  - Overhead de creación de threads
  - Contención de memoria
  - Limitaciones del hardware

### Número óptimo de threads

El número óptimo de threads determinado experimentalmente fue:

**(ESCRIBE AQUÍ TU RESULTADO)**

---

## Evidencia de Paralelismo

### Capturas del Monitor de Sistema

Inserta aquí tus capturas:

<img width="720" height="525" alt="image" src="https://github.com/user-attachments/assets/50ee3dfb-b23e-42f6-9453-dee3f204269d" />
![Uso de CPU](ruta/a/tu/imagen2.png)

### Observaciones

- Se observa uso simultáneo de múltiples núcleos.
- El uso de CPU aumenta con el número de threads.
- El trabajo se distribuye entre los cores → ejecución paralela real.

---

## Comparación con Otros Equipos

| Equipo | CPU | Cores | Threads óptimos | Tiempo mínimo |
|-------|-----|------|----------------|--------------|
| Equipo 1 |     |      |                |              |
| Equipo 2 |     |      |                |              |
| Equipo 3 |     |      |                |              |

---

## Implementación

```c
#pragma omp parallel for reduction(+:pi)
for (i = 0; i < num_pasos; i++) {
    x = (i + 0.5) * paso;
    pi += 4.0 / (1.0 + x * x);
}