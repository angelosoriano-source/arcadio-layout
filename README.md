# Arcadio
Arcadio Layout. Optimización para el español: alternativa pragmática a QWERTY.


<img width="1169" height="385" alt="ArcadioISO" src="https://github.com/user-attachments/assets/a60574c1-a81a-4c98-ad07-1965d8773a14" />


# ¿Qué es Arcadio?

Arcadio es una distribución de teclado diseñada para resolver de manera pragmática y eficiente las fallas biomecánicas más molestas al escribir en español, sin obligarte a reaprender a escribir desde cero.

# ¿Qué cambia respecto a QWERTY?

Arcadio mantiene **23 de las 27 letras** en su mismo dedo original (aunque cambien de fila o columna en el caso de los índices). Solo 2 letras cambian de dedo en la misma mano, y 2 cambian de mano.

Se respetan los atajos de teclado esenciales: `Ctrl + Z, X, C, V` no se mueven físicamente de su lugar habitual en QWERTY.

Esto da como resultado que conservas el **85% de tu memoria muscular** respecto a QWERTY.

# ¿Para quién está hecho?

1. **Usuarios prácticos:** Para quienes desean cuidar sus manos con algo simple, pero no pueden permitirse pasar meses reaprendiendo un teclado desde cero ni tienen el presupuesto para comprar hardware ergonómico costoso. Es compatible tanto con teclados en formato **ANSI** como **ISO**.

2. **Hispanohablantes (y usuarios multilingües):** Está optimizado principalmente para el español. Sin embargo, dada su arquitectura basada en frecuencias y biomecánica, rinde de buena manera en inglés, francés, portugués, italiano y demás lenguas de raíces romances o germánicas.

## Arcadio en Números (vs. QWERTY)

Analizado bajo el motor de **Cyanophage** en formato ISO con *Angle Mod* y el **analizador de Colemak-DH** para el idioma español:

| Métrica | Arcadio (Español) | QWERTY (Español) | ¿Qué significa para ti? |
| :--- | :---: | :---: | :--- |
| **Esfuerzo Base (*Effort*)** | **471.89** | 989.32 | **52% menos esfuerzo.** Tus dedos recorren menos de la mitad de distancia. |
| **Esfuerzo Total (*Word Effort*)** | **1278.1** | 2161.4 | **~41% menos desgaste** en palabras completas de uso real. |
| **Bigramas de un dedo (*SFB*)** | **1.64%** | 6.59% | **75% menos tropiezos.** Se eliminan combinaciones críticas como `de` (2.14% en QWERTY). |
| **Uso del bloque base** |    **74.38%**     |  39.37%   | **Casi 3 de cada 4 teclas que presiones no estirarás los dedos**. Se reduce el esfuerzo a menos de la mitad.
| **Estiramientos laterales (*LSB*)** | **0.97%** | 2.66% | **63% menos estiramientos** incómodos hacia las columnas centrales. |
| **Tijeras (*Scissors*)** | **0.27%** | 1.24% | **78% menos saltos** bruscos entre fila superior e inferior con dedos adyacentes. |
| **Balance de manos** | **53.45% / 46.55%** | 60.18% / 39.82% | **Simetría real.** Se corrige la sobrecarga crónica de la mano izquierda en español. |
| **Cambios de dedo** | **Solo 4** | 0 | **Curva de aprendizaje mínima.** Solo las letras `D, U, R, K` cambian de dedo. |


> **Nota sobre el bloque base:** Se refiere a las 10 posiciones ergonómicas de reposo natural considerando el movimiento de *curl* en los índices: las 8 teclas centrales de la fila guía (`A, S, E, T` y `N, I, O, P`) más las 2 posiciones de flexión natural (`C` y `R`).


Para sacarle el máximo provecho a Arcadio, guíate por la tabla de colores inferior. Se recomienda usar una digitación alternativa (*Angle Mod*), replicando el movimiento de *curl* (flexión) de la mano derecha también en la mano izquierda para lograr una escritura más natural y evitar girar la muñeca.


<img width="1605" height="425" alt="ArcadioISO mapa dedos " src="https://github.com/user-attachments/assets/be606771-52e7-4570-8561-00bb23d3683a" />


Si deseas comprobar más a fondo el rendimiento de Arcadio en otros analizadores (como KLA y el analizador de Colemak-DH), **por favor mira [Pruebas](/analysis/pruebas.md)**.

*(Nota: Para ver la documentación en inglés, consulta **[README-English](README-English.md)**).*

# Instalación

Vaya a [/windows](windows) o [/linux](linux) e instale Arcadio en su teclado ANSI o ISO.

# ¿Por qué se creó?

Nació de una necesidad personal. Soy venezolano, escribir es mi hobby y como estudiante universitario estaba cansado de que mis dedos sufrieran por la ineficiencia de QWERTY. 

Al no tener presupuesto para un teclado ortolineal o dividido, busqué alternativas de software (Dvorak, Colemak, Minimak). Ninguna me complació por completo, ya que están diseñadas casi exclusivamente para el idioma inglés y penalizan el flujo natural del español. Así que me puse manos a la obra durante 2 meses.

# ¿Cómo se diseñó?

Investigué a fondo las alternativas existentes para extraer lo mejor de cada una. Analicé la frecuencia de aparición de letras, bigramas y trigramas del español para ubicar las teclas más comunes en los dedos más fuertes y en la fila base, balanceando la carga de trabajo entre ambas manos.

Además, estudié la biomecánica de la mano para priorizar los movimientos más cómodos (como la flexión hacia adentro o *curl* y los desplazamientos verticales en lugar de estiramientos laterales). Escribir en un teclado convencional no es un movimiento anatómico natural, pero Arcadio busca hacerlo fluido sin destruir la memoria muscular previa.

> **Nota técnica:** En lugar de depender de algoritmos de fuerza bruta (como `Carpalx`) que suelen optimizar métricas abstractas a costa de desordenar por completo el teclado, Arcadio siguió un proceso de diseño iterativo guiado por frecuencias lingüísticas y restricciones ergonómicas. Cada iteración fue validada matemáticamente mediante los analizadores de **Cyanophage**, **Colemak-DH** y **Keyboard Layout Analyzer (KLA)**.


# Apoya el proyecto

Arcadio es un proyecto de código abierto y gratuito. Si esta distribución te ha resultado útil para mejorar tu comodidad al escribir o reducir la fatiga en tus manos, puedes apoyar su mantenimiento y desarrollo continuo a través de una donación voluntaria:

[**Apoyar en Ko-fi**](https://ko-fi.com/angelos23)
