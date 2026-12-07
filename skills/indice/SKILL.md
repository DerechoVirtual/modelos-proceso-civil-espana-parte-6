---
name: indice
description: "Índice de los 53 formularios (parte 6 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 6 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana-parte-6:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 6 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Escritos de trámite (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana` (Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)); `modelos-proceso-civil-espana-parte-2` (Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)); `modelos-proceso-civil-espana-parte-3` (Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-4` (Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-7` (Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Escritos de trámite (53)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 833 | Proposición de prueba en juicio verbal | 2013 | `proposicion-prueba-juicio-verbal-833` |
| 849 | Encabezamiento de escritos posteriores del procurador de una persona física | 2013 | `encabezamiento-escritos-posteriores-procurador-persona-849` |
| 854 | Otrosí: emplazamiento del demandado por auxilio judicial | 2013 | `otrosi-emplazamiento-demandado-auxilio-judicial-854` |
| 857 | Prueba pericial del demandado con justicia gratuita en juicio verbal | 2013 | `prueba-pericial-demandado-justicia-gratuita-juicio-857` |
| 858 | Renuncia a la dirección del asunto, dirigida al cliente | 2013 | `renuncia-direccion-asunto-dirigida-cliente-858` |
| 863 | Documentos del demandado en juicio verbal | 2013 | `documentos-demandado-juicio-verbal-863` |
| 864 | Sustitución en el interrogatorio: propuesta | 2013 | `sustitucion-interrogatorio-propuesta-864` |
| 865 | Admisión de la prueba documental en el juicio o vista | 2013 | `admision-prueba-documental-juicio-vista-865` |
| 868 | Recusar a peritos: modelo general | 2013 | `recusar-peritos-modelo-general-868` |
| 875 | Prueba por filmación, grabación e instrumentos semejantes | 2013 | `prueba-filmacion-grabacion-e-instrumentos-semejantes-875` |
| 887 | Demanda sin procurador: encabezamiento | 2013 | `demanda-sin-procurador-encabezamiento-887` |
| 888 | Personación del deudor alegando falsedad de firma | 2013 | `personacion-deudor-alegando-falsedad-firma-888` |
| 913 | Recusar a jueces y magistrados: modelo general | 2013 | `recusar-jueces-magistrados-modelo-general-913` |
| 926 | Escrito de conclusiones: modelo general | 2013 | `escrito-conclusiones-modelo-general-926` |
| 953 | Reconocimiento judicial: proposición en la comparecencia previa o la vista | 2013 | `reconocimiento-judicial-proposicion-comparecencia-previa-953` |
| 969 | Documentos presentados después de la vista o juicio | 2013 | `documentos-presentados-despues-vista-juicio-969` |
| 970 | Documentos presentados hasta la vista o juicio | 2013 | `documentos-presentados-hasta-vista-juicio-970` |
| 971 | Propuesta de interrogatorio domiciliario | 2013 | `propuesta-interrogatorio-domiciliario-971` |
| 972 | Propuesta de interrogatorio domiciliario por auxilio judicial | 2013 | `propuesta-interrogatorio-domiciliario-auxilio-judicial-972` |
| 973 | Propuesta de interrogatorio de colitigante | 2013 | `propuesta-interrogatorio-colitigante-973` |
| 974 | Propuesta de interrogatorio de la parte contraria | 2013 | `propuesta-interrogatorio-parte-contraria-974` |
| 975 | Propuesta de interrogatorio del titular de la relación jurídica | 2013 | `propuesta-interrogatorio-titular-relacion-juridica-975` |
| 976 | Preguntas para el interrogatorio de la propia parte | 2013 | `preguntas-interrogatorio-propia-parte-976` |
| 977 | Preguntas para el interrogatorio de la parte contraria | 2013 | `preguntas-interrogatorio-parte-contraria-977` |
| 978 | Impugnación de preguntas: propuesta | 2013 | `impugnacion-preguntas-propuesta-978` |
| 980 | Documentos del actor en la audiencia previa | 2013 | `documentos-actor-audiencia-previa-980` |
| 997 | Ampliar la demanda, objetiva y subjetivamente | 2013 | `ampliar-demanda-objetiva-subjetivamente-997` |
| 998 | Dictamen pericial sobre otras pruebas: proposición | 2013 | `dictamen-pericial-sobre-otras-pruebas-proposicion-998` |
| 1002 | Encabezamiento del dictamen pericial escrito | 2013 | `encabezamiento-dictamen-pericial-escrito-1002` |
| 1005 | Aportación de dictamen pericial posterior a la demanda o contestación | 2013 | `aportacion-dictamen-pericial-posterior-demanda-1005` |
| 1014 | Dictamen pericial por actuaciones procesales posteriores a la demanda | 2013 | `dictamen-pericial-actuaciones-procesales-posteriores-1014` |
| 1016 | Ampliación del reconocimiento judicial propuesta por la otra parte | 2013 | `ampliacion-reconocimiento-judicial-propuesta-otra-parte-1016` |
| 1017 | Encabezamiento del primer escrito del demandado, con procurador de persona física | 2013 | `encabezamiento-primer-escrito-demandado-procurador-1017` |
| 1018 | Sustitución en el interrogatorio del representante de la persona jurídica | 2013 | `sustitucion-interrogatorio-representante-persona-1018` |
| 1019 | Propuesta de interrogatorio de organismos públicos | 2013 | `propuesta-interrogatorio-organismos-publicos-1019` |
| 1024 | Otrosí: vista en la oposición o en su impugnación | 2013 | `otrosi-vista-oposicion-impugnacion-1024` |
| 1026 | Comparecer ante la Sala | 2013 | `comparecer-ante-sala-1026` |
| 1029 | Otrosí sobre tasas judiciales | 2013 | `otrosi-sobre-tasas-judiciales-1029` |
| 1031 | Otrosí: liquidación de tasas por persona jurídica obligada (general) | 2013 | `otrosi-liquidacion-tasas-persona-juridica-obligada-1031` |
| 1045 | Otrosí: dictamen pericial en la oposición por pluspetición | 2013 | `otrosi-dictamen-pericial-oposicion-pluspeticion-1045` |
| 1056 | Habilitación de fondos pedida por el procurador | 2013 | `habilitacion-fondos-pedida-procurador-1056` |
| 1064 | Resumen de la prueba practicada, por el demandado | 2013 | `resumen-prueba-practicada-demandado-1064` |
| 1065 | Resumen de la prueba practicada, por el demandante | 2013 | `resumen-prueba-practicada-demandante-1065` |
| 1093 | Ampliación objetiva de la demanda | 2013 | `ampliacion-objetiva-demanda-1093` |
| 1094 | Recusar después de la vista | 2013 | `recusar-despues-vista-1094` |
| 1095 | Otrosí: prueba pericial de beneficiario de justicia gratuita en juicio ordinario | 2013 | `otrosi-prueba-pericial-beneficiario-justicia-gratuita-1095` |
| 1096 | Otrosí: designación de archivos | 2013 | `otrosi-designacion-archivos-1096` |
| 1099 | Encabezamiento del procurador que representa una masa patrimonial | 2013 | `encabezamiento-procurador-representa-masa-patrimonial-1099` |
| 1105 | Otrosí: averiguación del domicilio del demandado | 2013 | `otrosi-averiguacion-domicilio-demandado-1105` |
| 1108 | Renuncia a la dirección del asunto, dirigida al Tribunal | 2013 | `renuncia-direccion-asunto-dirigida-tribunal-1108` |
| 1112 | Encabezamiento de demanda del procurador de turno de oficio | 2013 | `encabezamiento-demanda-procurador-turno-oficio-1112` |
| 1113 | Renuncia conjunta de abogado y procurador | 2013 | `renuncia-conjunta-abogado-procurador-1113` |
| 1116 | Encabezamiento de demanda del procurador de sociedad en concurso | 2013 | `encabezamiento-demanda-procurador-sociedad-concurso-1116` |
