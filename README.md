# Laboratorio 5 — Cadena de acondicionamiento de un ECG

Instrumentación Biomédica III · Escuela Profesional de Ingeniería Biomédica · Universidad Nacional Mayor de San Marcos

Archivos de soporte del Informe de Laboratorio N.º 5 (grupo G01): esquemáticos de LTspice, señal de ECG, mediciones y capturas de las simulaciones.

## Integrantes

| Apellidos y nombres | Código |
|---|---|
| Cava León, Elmer Alexis | 23190438 |
| Díaz Melendez, Sofia Marleny | 23190439 |
| Enriquez Villalobos, Cristhian Anghelo | 23190440 |
| Huarcaya Vasquez, Alice Gabriela | 23190121 |

Docente: Dra. María Elisia Armas Alvarado

## Cadena simulada

Señal de los electrodos (ECG de 1 mV + interferencia de 60 Hz de modo común, 2 Vpp + ruido de 1 kHz, 0,1 mV) → amplificador de instrumentación de tres op-amps (Gd = 101 × 10 = 1010) → filtro pasa-bajos Sallen-Key del Lab 4 (R = 8,2 kΩ, C1 = 220 nF, C2 = 100 nF, fc ≈ 137 Hz). Modelo UniversalOpAmp2 alimentado con ±12 V.

![Diagrama de bloques](figuras/Lab5_G01_diagrama_bloques.png)

## Resultados principales

| Magnitud | Valor |
|---|---|
| V(inp) pico a pico | 2,001 V |
| Pico R en V(inp) − V(inm) | 1,098 mV |
| Vmax en ina / out | 1,109 V / 1,012 V |
| Ruido de 1 kHz en ina / out (FFT) | −24,36 dB / −58,73 dB (atenuación de 34,37 dB) |
| RR promedio / frecuencia cardiaca | 1 s / 60 lpm |

Todos los valores están en [`datos/Lab5_G01_mediciones.csv`](datos/Lab5_G01_mediciones.csv).

## Contenido

| Carpeta / archivo | Descripción |
|---|---|
| `esquematicos/Lab5_G01_EtapaA.asc` | Fuentes en serie que simulan la señal de los electrodos |
| `esquematicos/Lab5_G01_EtapaB.asc` | Amplificador de instrumentación (salida ina) |
| `esquematicos/Lab5_G01_EtapaC.asc` | Cadena completa con el filtro pasa-bajos (salida out) |
| `esquematicos/ECG_G01.txt` | Señal de ECG del grupo para la fuente PWL |
| `datos/` | Mediciones de las tres etapas |
| `figuras/` | Diagrama de bloques |
| `capturas/` | Capturas de LTspice de cada etapa: esquemático, formas de onda, SPICE Output Log y FFT |

## Cómo reproducir la simulación

1. Descargar la carpeta `esquematicos/` completa: el archivo `ECG_G01.txt` debe estar en la misma carpeta que los `.asc`, porque la fuente VECG lo lee con la ruta relativa `PWL file=ECG_G01.txt`.
2. Abrir el `.asc` de la etapa en LTspice (26.1.1) y ejecutar la simulación.
3. Los resultados de las directivas `.meas` aparecen en el SPICE Output Log (Ctrl + L).
