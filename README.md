# Copulas & Brownian Motion in Finance

Dos casos prácticos de modelización estadística aplicada a mercados financieros: dependencia multivariante mediante cópulas y simulación de precios con movimiento browniano (fraccional) y modelos de volatilidad estocástica.

Entregable de la asignatura de **Modelización de Datos** (4º curso).

## Caso práctico 1 — Modelización mediante cópulas

**Análisis de Dependencia Multivariante en Mercados Financieros.**

Se modeliza la estructura de dependencia de una cartera diversificada de 4 activos (AAPL, MSFT, JPM, XOM) siguiendo la descomposición de Sklar: ajuste de las distribuciones marginales de los rendimientos logarítmicos diarios de cada activo y, después, de su estructura de dependencia conjunta mediante cópulas tipo Vine, con evaluación final del ajuste.

- Archivo: [`CasoPractico1_Final.Rmd`](CasoPractico1_Final.Rmd)
- Informe renderizado: [`CasoPráctico1_Modelización-mediante-cópulas.pdf`](CasoPráctico1_Modelización-mediante-cópulas.pdf)

## Caso práctico 2 — Movimiento browniano aplicado a Bitcoin

**Simulación de criptoactivos a partir de series de precios.**

Se modeliza la dinámica de precios de Bitcoin (BTC-USD, 2018–actualidad) mediante procesos estocásticos en tiempo continuo, en dos fases:

1. **Análisis de persistencia (índice de Hurst)**: estimación del exponente de Hurst para determinar si la serie sigue un Movimiento Browniano Geométrico estándar ($H=0.5$) o requiere un Movimiento Browniano Fraccional ($H \neq 0.5$).
2. **Modelización de volatilidad (Heston)**: ajuste de un modelo de Heston para capturar la dinámica de la varianza en el tiempo, dada la presencia de colas pesadas y agrupamiento de volatilidad típica de los criptoactivos.

- Archivo: [`CasoPractico2_Final.Rmd`](CasoPractico2_Final.Rmd)
- Informe renderizado: [`CasoPractico2_Aplicación-movimiento-browniano-en-Bitcoin.pdf`](CasoPractico2_Aplicación-movimiento-browniano-en-Bitcoin.pdf)

## Datos

Ambos casos descargan los datos directamente desde Yahoo Finance con el paquete `quantmod` de R en tiempo de ejecución — no se incluyen datasets estáticos en el repositorio.

## Requisitos

Los `.Rmd` usan los siguientes paquetes de R:

```
quantmod
PerformanceAnalytics
VineCopula
ghyp
mvtnorm
GGally
reshape2
ggplot2
tseries
rugarch
longmemo
pracma
msde
```

## Autores

- Nasim El Arifi Ahmed
- Jose Francisco Rabasco Burillo
- Marcos Yordanov Marín
