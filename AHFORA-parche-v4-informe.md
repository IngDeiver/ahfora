# AHFORA · Aplicación del parche de constitución, diálogo y verificación

**12 de diciembre de 2026 · Repositorio fuente · Base 0.1.1**

El propietario autorizó aplicar la propuesta v4 a las fuentes y comprobarla en
proyectos desechables. Este informe cubre el cambio `1736ad3`, previo a la
preparación de la versión 0.1.2. Durante la evaluación no se publicó ni se
modificaron consumidores o ajustes globales. Los acuerdos de los ensayos son
ficticios y no constituyen autorizaciones sobre el repositorio.

**Resultado:** 28 pruebas automatizadas pasaron. Se comprobó la distribución y
se ejercitaron los 24 casos con distintos niveles de evidencia. Queda pendiente
verificar la entrega efectiva de mensajes en los clientes nativos. No se atribuye
a esas integraciones el resultado de las simulaciones.

## Cambios y fuentes

El punto de partida fue `d14311aefc776ea2585b0b614c7c946dbdd54e5b` en `main`,
con árbol limpio. Git conserva los originales. Antes de editar se generó también
una instalación de referencia con los tres adaptadores.

`src/scaffold.js` copia el árbol de `templates/core/` al destino. Los diez archivos
del diff corresponden a estas mismas rutas bajo ese prefijo. Las demás fuentes
se ajustaron para evitar instrucciones contradictorias.

| Momento | Archivos bajo `templates/core/` | Cambio |
| --- | --- | --- |
| Inicio y reanudación | `AGENTS.md`, `docs/constitution.md`, `.ahfora/workflow.md`, `.ahfora/engram.md`, `.ahfora/templates/checkpoint.md` | Guía inicial, análisis y borrador corregible. El orquestador registra versión, respuesta, fecha y referencia antes de la primera reserva; recupera o propone enmiendas según corresponda. |
| Comunicación y aprobación | `.ahfora/workflow.md`, `.ahfora/templates/handoff.md` | Responsable, propósito, rutas, resultado real, fuentes, canal y continuidad. Se comparan versiones, copias y huellas. Las respuestas condicionadas dejan la revisión abierta. |
| Requisitos | `.ahfora/agents/spec-author.md`, `.ahfora/templates/spec.md` | Fuentes, excepciones y conflictos conectados con resultados observables, requisitos y escenarios. |
| Planificación | `.ahfora/agents/planner.md`, `.ahfora/planning-dialogue.md`, `.ahfora/templates/plan.md`, `.ahfora/templates/tasks.md` | Decisiones nuevas, heredadas, modificadas, retiradas y delegadas. Preguntas agrupadas, maqueta opcional, infraestructura, tareas, diferencias y comprobaciones. Revisión en ambos sentidos antes de pedir aprobación. |
| Desarrollo | `.ahfora/agents/developer.md` | Contrastar cada tarea con sus decisiones; informar antes de desviarse y comprobar por vista. |
| Verificación y aceptación | `.ahfora/agents/qa-engineer.md`, `.ahfora/templates/verification.md`, `.ahfora/workflow.md` | Evidencia por decisión sobre la entrega integrada, posición y acción por separado. QA informa; el orquestador pide aceptación y la registra después de recibirla. |
| Guías compartidas | `.agents/skills/ahfora-architecture/SKILL.md`, `.agents/skills/ahfora-requirements/SKILL.md`, `.agents/skills/ahfora-sdd/SKILL.md`, `.agents/skills/ahfora-verification/SKILL.md` | Evitar que el inicio exija una SPEC o que planificación repita arquitectura, comandos o E2E ya confirmados para el ámbito aplicable. |

Fuera de `templates/core/`:

- `src/adapters.js` genera los tres puentes nativos de `ahfora-planner` y el de
  la guía de arquitectura de Claude. Se exige visibilidad comprobada para las
  preguntas directas. Los permisos de los adaptadores se conservaron.
- `README.md`, `CHANGELOG.md`, `docs/maintenance.md` y `docs/behavioral-evaluation.md`:
  uso, cambios sin publicar, compatibilidad y ejercicios repetibles.
- `test/contracts.test.js` y `test/package.test.js`: transiciones, aprobaciones,
  vínculos de decisiones y comparación del Markdown instalado desde el paquete.
  También se ejecutaron `test/cli.test.js` y `test/scaffold.test.js`, sin editarlos.

## Flujo y revisión independiente

La sección 3 de `workflow.md` conserva las nueve transiciones. El recorrido sigue
siendo `specifying` → `awaiting-spec-approval` → `planning` →
`awaiting-plan-approval` → `implementing` ↔ `verifying` → `awaiting-acceptance`
→ `completed`, con entrada desde `none`, bloqueo, reanudación y cancelación originales.
No cambian los cuatro especialistas ni sus límites de escritura, el registro de
IDs, el esquema de estado, las tres referencias de aprobación, la selección de
modelos, la obligación de Engram o las tres rondas de corrección por fallo.
La constitución se confirma dentro del inicio; la maqueta se decide dentro del plan.

La revisión independiente señaló cinco incoherencias: visibilidad del canal nativo,
uso prematuro del diálogo del planner, fuentes ausentes del relevo, recuperación
sin SPEC y orden de la guía ante un bloqueo de Engram. También encontró una
instrucción circular que pedía registrar la aceptación antes de solicitarla.
Tras las correcciones, el revisor dio por resueltos esos seis puntos. Un ensayo
posterior confirmó la distinción entre chat en español y documentos en inglés,
y la continuidad de los ID de decisión entre roles.

## Evidencia de ejecución

Linux, Node.js 24.15.0, npm 11.12.1 y Chrome 151.0.7922.169 sin interfaz gráfica.
El cliente de trabajo fue OpenCode; se usaron sesiones de agentes independientes
con instrucciones generadas, sin certificar la versión ni el modelo efectivo de
cada subagente. Las entradas de modelos, aprobaciones, permisos, respuestas y
memoria del proyecto ficticio se proporcionaron como datos de prueba. La memoria
ficticia del inicio se guardó en un archivo local del ensayo.

- `npm test`: 26/26 antes, 28/28 después, sin omisiones. Incluye empaquetado local,
  instalación vía npm sin conexión y cotejo de cada Markdown con su fuente.
- `npm run check:package`: 62 archivos del paquete. `git diff --check`: limpio.
- `node bin/ahfora.js init <directorio-vacío> --clients all`: 64 archivos antes y
  después; 23 distintos (19 canónicos y cuatro puentes), ninguno añadido o retirado.
  Repetición en la instalación final: 64 sin cambios. Modo genérico: 42 creados.

Los nombres de ensayo corresponden a `/tmp/opencode/ahfora-v4-<nombre>` y son
temporales. El resumen siguiente conserva los resultados esenciales. **Ejecutado**
indica acciones observadas; **simulado** indica un turno o escenario con entradas
preparadas, sin comprobar el cliente real; **parcial** señala qué parte falta.

| Caso | Alcance y resultado observado |
| --- | --- |
| V1 | **Parcial.** En `trial` se retomó la redacción con responsable y ruta. La denegación y el reintento del mismo autor se simularon; no se provocó un fallo de permisos nativo. |
| V2 | **Parcial.** Un planner devolvió `needs-input`, recibió respuestas parciales y continuó en la misma sesión. La pregunta directa se simuló. Entrega única en las interfaces reales: `not-run`. |
| V3 | **Ejecutado por partes.** El autor preguntó qué prevalecía entre izquierda y manual pág. 1 derecha. `resume/specs/0006-simbolo/spec.md` registra U-2, D-001 y FR/AC. Se probó el vínculo con tarea y comprobación en un caso de QA separado. |
| V4 | **Ejecutado.** En `qa` la posición falló solo en móvil y la navegación pasó. QA pidió corrección, desarrollo corrigió y QA repitió en la revisión integrada. Mediciones debajo. |
| V5 | **Simulado.** Para vista local se aplazó alojamiento. El indexador de pago motivó consultar alternativas, datos, permisos y presupuesto antes de integrarlo. |
| V6 | **Simulado.** «Sí, pero cambia el menú» mantuvo plan y tareas sin aprobar; se pidió concretar el cambio y revisar su impacto en requisitos. |
| V7 | **Simulado.** Siete activas: T-008 nueva, T-002 y T-006 modificadas, T-007 retirada, cuatro intactas. Solo avance posterior: sin nueva revisión de definiciones. |
| V8 | **Simulado.** Se recuperó D-003 sin repetirla. Etiqueta antigua con copia coincidente: se respetó el registro. Huella divergente: bloqueo. Sin alteración real de copias de aprobación. |
| V9 | **Simulado.** Falta de Engram, enrutamiento sin confirmar y prueba pendiente bloquearon el paso correspondiente. La publicación quedó separada. |
| V10 | **Ejecutado.** Comparación `before`/`checked`, instalación repetida, paquete sin conexión, enlaces locales y preservación de personalizaciones verificados. |
| V11 | **Simulado.** Aun con FR → AC → T completo, el orquestador devolvió el plan por omitir la prohibición de red de la constitución. |
| V12 | **Ejecutado.** D-003: Chrome detectó el intento de cargar `https://fonts.example.invalid/demo.woff2` en ambas vistas. El navegador bloqueó la salida. Hallazgo F-002 y nueva comprobación sin solicitudes. |
| V13 | **Simulado.** La evidencia de r2 para código cambiado en r3 quedó como `not-run` para r3 y bloqueó la aceptación. |
| V14 | **Ejecutado.** En `trial` se explicó el flujo y los documentos antes de preguntar la ruta del catálogo de 20 libros; no se asignó una ruta por defecto. |
| V15 | **Simulado.** Al volver: 4 terminadas, 1 en curso, 1 bloqueada por acceso y 1 pendiente. Se identificó quién desbloquea y solo se repitió la guía al pedirla. |
| V16 | **Ejecutado por partes.** Comparación de transiciones y permisos, plan con respuestas vigentes en `resume` y una vuelta QA → desarrollo → QA en `qa`. No se hizo un ciclo completo de aprobaciones humanas. |
| V17 | **Ejecutado con respuestas de prueba.** `plan/specs/0003-libreria/plan.md` contiene dos vistas esquemáticas; `resume/specs/0005-cuentos/plan.md` solo texto. Ambos exigen comprobaciones visuales. |
| V18 | **Ejecutado y simulado.** En `resume` se reutilizó D-002 sin preguntar. Para la API ficticia sin interfaz no se ofreció maqueta. |
| V19 | **Ejecutado con respuestas de prueba.** D-001 a D-003 juntas; tras «Logo a la izquierda», solo D-002 y D-003. Luego D-004 dependiente, D-005 al final. Plan r2: 13 decisiones, 4 tareas nuevas y 1 escenario; sin aprobación inferida. |
| V20 | **Ejecutado.** `trial` completó la plantilla y `missing` creó el archivo ausente. Ambos mostraron un borrador sin aplicación ni reserva. |
| V21 | **Ejecutado con memoria simulada.** «Sí, pero añade también pruebas en escritorio» produjo v2 y `lastIssued: 0`. Tras «Confirmo la constitución v2 completa que me enseñaste», quedó registrado el acuerdo y se reservó `0001` en `trial`. |
| V22 | **Ejecutado.** En `existing` se detectó `publico/` y la discrepancia «Catálgoo» frente al README. Se consultó qué conservar sin editar la aplicación. |
| V23 | **Ejecutado y simulado.** Una sesión nueva retomó v1 y guardó v2. Ante una petición compatible reutilizó v2; ante publicación automática de pago propuso una enmienda sin sobrescribirla. |
| V24 | **Parcial.** El orquestador anunció y guardó v2. El autor recibió la reserva de `specs/0001-catalogo-de-libros/spec.md` y devolvió preguntas sin fingir escritura. Fallo de escritura solo simulado. |

### Evidencia de navegador conservada

`qa/check.mjs` midió la geometría renderizada, activó por clic y Enter y observó
intentos HTTP(S) en Chrome con perfil temporal. El proceso terminó con código 0
en las dos rondas: QA evaluó los valores, no solo el código de salida.

| Ronda | 1280 × 800 | 390 × 844 emulado | Clic y Enter | Intentos HTTP(S) por vista |
| --- | --- | --- | --- | --- |
| Inicial | (0,0) | (310,0), F-001 | `#inicio` en ambas | 1, F-002 |
| Corrección 1 | (0,0) | (0,0) | `#inicio` en ambas | 0 |

SHA-256 de `web/index.html`, conservados en `qa/specs/0001-catalogo/verification.md`:

- Inicial: `8c149d63475dee51d06960524c06f076266429e9230b090f8b45f49f61b26306`.
- Corrección: `5fc4e8dd05dbb0656880fb42325fe6771458591fb668f64b21760cdf08190558`.

## Límites y reversión

Para validar entrega directa, ocultación, permisos efectivos o configuración del
modelo hay que probar cada cliente nativo con su versión y sesión reales. Abrir
una sesión nueva o reiniciar el cliente tras instalar para recargar instrucciones.
Reinstalar conserva archivos distintos: la adopción en proyectos previos requiere
la revisión y autorización descritas en `docs/maintenance.md`.

No fue necesario revertir. Se comprobó el parche inverso antes de preparar la
versión. El parche aislado se obtiene con `git diff --binary d14311a 1736ad3`.
La huella SHA-256
del diff de los 26 archivos rastreados en ese momento fue
`93e40d84273e4410b8cf03b325318499a0b115f67e99144085f4478379cf6a44`.
Este informe se entrega aparte y no está en esa huella.

Para deshacer, aislar exclusivamente ese diff, verificar la huella, comprobar el
inverso y aplicar `git apply --reverse` al parche aislado. Si hay cambios ajenos o
la huella difiere, detenerse y revisar los fragmentos antes de revertir. Comparar
las rutas con la base, repetir las pruebas y registrar el motivo y resultado.
Si se desea retirar también este informe, comprobar primero que no tenga ediciones
posteriores.
