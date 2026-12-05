

# ChickenVerse 

[![Download Dataset](https://img.shields.io/badge/Download-Dataset-blue?logoColor=white)](https://zenodo.org/records/20672799)
[![Read Paper](https://img.shields.io/badge/Read-Paper-orange)](https://doi.org/10.2139/ssrn.7232911)


**ChickenVerse** es un conjunto de datos a gran escala y de acceso abierto para visión por computadora en el monitoreo del bienestar de pollos de engorde. Abarca imágenes y videos de cinco instalaciones avícolas e incluye dos subconjuntos complementarios, **ChickenDet** y **ChickenAct**, cada uno con divisiones recomendadas de entrenamiento/validación/prueba y protocolos de evaluación.

> **Prepublicación:** [*ChickenVerse: Un conjunto de datos abierto, a gran escala y multitarea para la detección, segmentación y reconocimiento del comportamiento de pollos*](https://doi.org/10.2139/ssrn.7232911) | A. Amirivojdan et al., Universidad de Tennessee.

---

## ChickenDet

ChickenDet es un conjunto de datos en formato COCO para **detección de objetos** y **segmentación de instancias**. Contiene **6,539 imágenes** con **153,764 instancias de aves anotadas**, cada una con una caja delimitadora y una máscara a nivel de píxel mutuamente consistentes. Los fotogramas se muestrearon de grabaciones con vista cenital a intervalos de cinco minutos para maximizar la diversidad visual, y las anotaciones se generaron con CVAT utilizando etiquetado de máscaras asistido por SAM 2. El conjunto de datos está particionado por instalación de origen: el conjunto de entrenamiento abarca múltiples granjas y geometrías de cámaras, el conjunto de validación proviene de jaulas de investigación de JARTU, y el conjunto de prueba es un gallinero comercial de engorde completamente reservado (F4), lo que convierte las puntuaciones de prueba en una medida de transferencia entre instalaciones.

![ChickenDet](ChickenDet.png)

| División     | Imágenes    | Instancias   | Inst. prom./img |
|:----------|----------:|------------:|---------------:|
| Entrenamiento     |     5,222 |     116,329 |           22.3 |
| Validación       |     1,067 |      24,815 |           23.3 |
| Prueba      |       250 |      12,620 |           50.5 |
| **Total** | **6,539** | **153,764** |       **23.5** |

---

## ChickenAct

ChickenAct es un conjunto de datos de clasificación de video para el **reconocimiento de comportamiento de pollos de engorde**. Contiene **15,250 clips de video cortos de una sola ave** que abarcan **15 clases de comportamiento relevantes para el bienestar** (p. ej., comer, beber, caminar, descansar, asearse, baños de polvo). Los clips se generaron automáticamente mediante un pipeline de detección, seguimiento y recorte basado en un detector RT-DETRv2 afinado con ChickenDet y un rastreador Norfair, y luego se etiquetaron manualmente a través de una interfaz de anotación ligera. Cada clip se almacena como un archivo MP4 a la velocidad de fotogramas original, organizado en carpetas por clase.


https://github.com/user-attachments/assets/01ddf09b-962c-4c3e-a70c-004564f02543


| División     | Clips      | Clases |
|:----------|-----------:|--------:|
| Entrenamiento     |     11,278 |      15 |
| Validación       |      1,829 |      15 |
| Prueba      |      2,143 |      15 |
| **Total** | **15,250** |  **15** |

---

## Licencia

Este conjunto de datos está licenciado bajo la [Licencia Internacional Creative Commons Atribución-NoComercial-CompartirIgual 4.0 (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Puede compartir y adaptar los datos para fines no comerciales, siempre que otorgue el crédito adecuado y distribuya cualquier derivado bajo la misma licencia.
