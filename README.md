# Simulación Térmica T(x) — Campus Verde UPN Los Olivos

## Descripción

Simulación interactiva del modelo de temperatura funcional **T(x)** desarrollada como parte del Capítulo III (punto 4.2) del proyecto *Hacia un Campus Verde: Diseño Energético Sostenible* de la Universidad Privada del Norte, sede Los Olivos.

## Contenido del punto 4.2

- Modelado de la temperatura como función continua periódica: `T(x) = T₀ + A·cos(2πx/12 − φ)`
- Análisis de continuidad y discontinuidad
- Identificación de puntos críticos (máximos, mínimos, inflexiones, discontinuidades prácticas)
- Simulación de eficiencia fotovoltaica estimada por mes
- Derivadas T'(x) y T''(x) del modelo
- Comparación de nubosidad vs temperatura

## Funcionalidades interactivas

- Controles deslizantes para modificar parámetros del modelo (Amplitud, Temperatura media, Fase)
- Haz clic en cualquier punto del gráfico principal para ver el análisis detallado del mes
- Tres pestañas: Análisis diferencial · Eficiencia fotovoltaica · Nubosidad vs T(x)
- Tabla de eficiencia mensual con visualización por barras

## Cómo usar en GitHub Pages

1. Sube el archivo `index.html` a un repositorio de GitHub
2. Ve a **Settings → Pages**
3. En *Source*, selecciona la rama `main` y carpeta `/root`
4. Guarda y espera 1–2 minutos
5. La URL será: `https://<tu-usuario>.github.io/<nombre-repositorio>/`

## Datos base

| Variable | Valor |
|---|---|
| Ubicación | Los Olivos, Lima — 11.97°S, 77.06°W |
| T máx. global | 28°C (Febrero) |
| T mín. global | 15°C (Agosto) |
| Amplitud térmica | 13°C |
| Temperatura media | 21.5°C |
| Período óptimo FV | Junio – Octubre |

## Equipo

- Gonzáles Ordóñez, Hans Bryan — Ing. Electrónica
- Pedreros Guzmán, Valentino — Ing. de Sistemas
- Pro Huapaya, Sebastián Yazzid — Ing. de Sistemas
- Oriundo Lloclla, Fabian Misael — Ing. de Software
- Ccamato Huarcaya, Aaron — Arquitectura y Urbanismo

**Docente asesor:** Cueva Meléndez, Pedro Antonio  
**Sede:** Los Olivos · **Año:** 2026
