<!--
Plantilla del cuerpo de una issue de Pruebas (QA) en Servia.
Hay una por historia del MVP y vive en el repo de la app donde el usuario hace la acción:
Servia_Movil (cliente) o Servia_UI (negocio). Si la historia está en las dos apps, una en cada una.
Si la historia es solo de la API, vive en Servia_BE.
No lleva rama. Es sub-issue de la misma épica que las issues que prueba.

Ejemplo real: akirasoftutl/Servia_Movil#6.
-->
## Qué se prueba

<la historia de punta a punta: qué parte de la app y qué parte de la API>

## Cuándo

Cuando <issues que prueba> estén fusionadas en `dev`.

## Casos de prueba

- [ ] <un caso por criterio de aceptación, incluidos los casos de error>

## Si algo falla

Abre un **Reporte de error** en el repo donde está la falla (la app o `Servia_BE`), enlázalo aquí y deja esta issue abierta hasta que se corrija.

## Relacionado

- Épica: akirasoftutl/Servia_Contexto#<n> · Historia completa: [MVP-xx](https://github.com/akirasoftutl/Servia_Contexto/blob/main/docs/mvp.md#mvp-xx-...)
- Prueba: <issues>

## Rama

No lleva rama: se prueba sobre `dev`.
