# Exam maths data, by Cinkify

Two open datasets on what comes up in maths exams, one for Edexcel International A Level and one for Spain’s university entrance exam. You can reuse both under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with credit to Cinkify and a link to the page of the study.

*En español, más abajo.*

## Edexcel International A Level Maths, topic by topic

[`edexcel-ial-maths-topics.csv`](edexcel-ial-maths-topics.csv) covers the 106 specification points of P1, P2, P3, P4, S1 and M1, and the number of past papers each one came up in. We read 117 papers, from January 2019 to October 2025. 53 of the 106 points came up in every paper of their unit.

| Column | Meaning |
|---|---|
| `unit` | P1 to P4, S1 or M1 |
| `specification point` | Number of the point in the specification |
| `topic` | Short name of the topic |
| `papers it came up in` | Papers with at least one question part on it |
| `papers read` | Papers of that unit we read |
| `question parts` | Question parts that test it |
| `marks of those questions` | Marks of those parts |

One part can test more than one point, so the marks add up to more than the papers are worth. Past papers show what has come up, not what will.

Study and chart: [What comes up in Edexcel International A Level Maths](https://cinkify.com/a-level-maths/what-comes-up/)

![Points that came up in every paper](ial-every-paper.png)

## PAU de Matemáticas II en Madrid, apartado por apartado

[`pau-madrid-matematicas-ii.csv`](pau-madrid-matematicas-ii.csv) recoge los 355 apartados de los 20 exámenes que ha publicado Madrid desde 2020, con el modelo de 2027 incluido. De cada uno tienes los puntos, el bloque, el tema, el contenido, si la pregunta era obligatoria y el enlace al documento oficial. Va separado por punto y coma y con coma decimal, para abrirlo directamente en una hoja de cálculo.

Cada apartado lleva un solo contenido, el que más pesa. Contamos todas las opciones, también las que cada alumno deja sin contestar. Solo hablamos de Madrid, porque otras comunidades tienen su propio formato.

Estudio y gráficas: [Cómo ha cambiado la PAU de Matemáticas II en Madrid](https://cinkify.com/es/pau/como-ha-cambiado-matematicas-ii/)

![Puntos que no puedes elegir](pau-obligatorias.png)

## How to cite · Cómo citarlo

> Cinkify (2026). *Exam maths data*. CC BY 4.0. https://cinkify.com/a-level-maths/what-comes-up/

> Cinkify (2026). *Qué cae en la PAU de Matemáticas II de Madrid*. CC BY 4.0. https://cinkify.com/es/pau/como-ha-cambiado-matematicas-ii/

## Who we are · Quiénes somos

[Cinkify](https://cinkify.com/about/) is a maths app with an AI tutor that reads your handwritten working and asks about the step that went wrong. We are not affiliated with Pearson or with any exam board or university. The exam papers belong to their owners and are not included here.

[Cinkify](https://cinkify.com/es/quienes-somos/) es una aplicación de matemáticas con un tutor de IA que lee tu desarrollo a mano y te pregunta por el paso que falla. No tenemos relación con ninguna universidad ni con ningún organismo examinador. Los exámenes son de sus autores y aquí no se incluyen.

Found a mistake? Open an issue. ¿Has visto un fallo? Abre una incidencia.
