# Proyecto 04: Auditor de Calidad y Sesgos en Selección de Personal

## 1. Problema de negocio
En un proceso de selección de personal, los datos pueden venir con errores (como experiencia negativa o puntajes faltantes) y los resultados pueden mostrar desigualdades entre grupos. Este script audita los registros en **Python puro** para limpiar los datos, medir resultados por grupo y detectar posibles alertas de falta de equidad.

## 2. Estructura del código
El proyecto está dividido en tres funciones sencillas y fáciles de leer:
- `depurar_candidatos`: separa los perfiles válidos de los que tienen experiencia negativa o puntaje `None`.
- `calcular_metricas_grupo`: calcula el total válido, el puntaje técnico medio y la tasa de contratación de cada grupo.
- `evaluar_equidad`: compara las tasas de contratación y las notas medias para comprobar si se activa la alerta.

## 3. Métricas y hallazgos principales
- **Calidad del dato:** De 11 candidatos iniciales, se descartan 2 registros inválidos (`C09` por experiencia `-1` y `C10` por puntaje `None`), quedando **9 candidatos válidos** (5 en `Grupo_1` y 4 en `Grupo_2`).
- **Grupo_1:** Puntaje técnico medio de **81.0** y tasa de contratación del **80.0%** (4 de 5).
- **Grupo_2:** Puntaje técnico medio de **87.5** y tasa de contratación del **25.0%** (1 de 4).
- **Alerta de equidad:** Existe una brecha de **55.0 puntos porcentuales** en contratación a pesar de que el `Grupo_2` tiene un puntaje técnico medio superior (6.5 puntos más).

## 4. Conclusión de negocio
El análisis activa la alerta de revisión: no basta con mirar el resultado final sin auditar antes los datos ni comparar cómo se están tomando las decisiones entre grupos con buen rendimiento técnico.
