---
name: indice
description: "Índice de los 48 formularios de Proceso laboral: conciliación, demandas y escritos — Escritos de trámite II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Proceso laboral: conciliación, demandas y escritos — Escritos de trámite II: índice de formularios

> Plugin `formularios-laboral-tramite-2` · 48 formularios · normativa revisada el 25-11-2026.

## Qué es

Para litigar en lo social: papeleta de conciliación ante el SMAC, reclamación previa, demandas (cantidad, reconocimiento de derechos, relación laboral, tutela), otrosíes, prueba, poder apud acta, acumulación y escritos de trámite ante la Sección de lo Social. Los recursos y la ejecución están en `formularios-recursos-y-ejecucion-laboral`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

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

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-laboral-tramite-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-laboral`: Demandas y solicitudes y Contestaciones y oposiciones
- `formularios-laboral-tramite-1`: Escritos de trámite I
- `formularios-laboral-comunicaciones-y-actas`: Comunicaciones y cartas y Actas, estatutos y escrituras

### Escritos de trámite y otros (48)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0707 | Pedir la conciliación anticipada ante el tribunal | `pedir-conciliacion-anticipada-ante-tribunal-lab-0707` |
| LAB-0709 | Monitorio laboral - escrito del demandante tras la oposición de la empresa | `monitorio-laboral-escrito-demandante-tras-oposicion-lab-0709` |
| LAB-0710 | Falso autónomo - demanda de reconocimiento de relación laboral | `falso-autonomo-demanda-reconocimiento-relacion-laboral-lab-0710` |
| LAB-0713 | Falso autónomo - papeleta de conciliación previa en el SMAC | `falso-autonomo-papeleta-conciliacion-previa-smac-lab-0713` |
| LAB-0715 | Incumplimiento de precontrato de trabajo - demanda de daños y perjuicios | `incumplimiento-precontrato-trabajo-demanda-danos-lab-0715` |
| LAB-0718 | Reconocimiento de relación laboral con una entidad pública - demanda | `reconocimiento-relacion-laboral-entidad-publica-demanda-lab-0718` |
| LAB-0728 | Pedir actos preparatorios o prueba anticipada | `pedir-actos-preparatorios-prueba-anticipada-lab-0728` |
| LAB-0734 | Petición de que se cite a juicio al Fondo de Garantía Salarial | `peticion-cite-juicio-fondo-garantia-salarial-lab-0734` |
| LAB-0763 | Petición de la empresa de acumular la demanda de extinción y la de despido del mismo trabajador | `peticion-empresa-acumular-demanda-extincion-despido-lab-0763` |
| LAB-0765 | Impugnación de la resolución de la Comisión de Justicia Gratuita que reconoce el derecho | `impugnacion-resolucion-comision-justicia-gratuita-lab-0765` |
| LAB-0774 | Impugnación del acuerdo alcanzado en conciliación ante el letrado de la Administración de Justicia | `impugnacion-acuerdo-alcanzado-conciliacion-ante-lab-0774` |
| LAB-0775 | Escrito que propone prueba y pide su práctica en el proceso laboral | `escrito-propone-prueba-pide-practica-proceso-laboral-lab-0775` |
| LAB-0778 | Escrito que solicita que se cite a los testigos para el acto del juicio | `escrito-solicita-cite-testigos-acto-juicio-lab-0778` |
| LAB-0779 | Impugnación de la revocación del derecho a asistencia jurídica gratuita por declaración errónea | `impugnacion-revocacion-derecho-asistencia-juridica-lab-0779` |
| LAB-0791 | Escrito que subsana los defectos de la petición inicial del monitorio laboral | `escrito-subsana-defectos-peticion-inicial-monitorio-lab-0791` |
| LAB-0793 | Petición de acto preparatorio para que declare aquel contra quien se va a dirigir la demanda | `peticion-acto-preparatorio-declare-aquel-contra-quien-lab-0793` |
| LAB-0801 | Incidente de nulidad de actuaciones contra la resolución que pone fin al proceso en el orden social | `incidente-nulidad-actuaciones-contra-resolucion-pone-lab-0801` |
| LAB-0814 | Petición del demandado de terminar el proceso por satisfacción extraprocesal o pérdida de objeto | `peticion-demandado-terminar-proceso-satisfaccion-lab-0814` |
| LAB-0821 | Proposición del interrogatorio de una administración o entidad pública a través de su representante | `proposicion-interrogatorio-administracion-entidad-lab-0821` |
| LAB-0841 | Impugnación de la tasación de costas en el proceso laboral | `impugnacion-tasacion-costas-proceso-laboral-lab-0841` |
| LAB-0854 | Petición del beneficiario de la sentencia de que se le entregue lo consignado por el recurrente | `peticion-beneficiario-sentencia-le-entregue-lo-lab-0854` |
| LAB-0861 | Petición del trabajador de ejecutar la sentencia de traslado injustificado y extinguir su contrato | `peticion-trabajador-ejecutar-sentencia-traslado-lab-0861` |
| LAB-0862 | Otrosí de demanda pidiendo acumular los autos de extinción por voluntad del trabajador y de despido | `otrosi-demanda-pidiendo-acumular-autos-extincion-lab-0862` |
| LAB-0870 | Otrosí para acumular los procesos de resolución del contrato por el trabajador y de despido | `otrosi-acumular-procesos-resolucion-contrato-lab-0870` |
| LAB-0871 | Incidente de nulidad de actuaciones por defectos en la comunicación del proceso | `incidente-nulidad-actuaciones-defectos-comunicacion-lab-0871` |
| LAB-0888 | Petición del trabajador a sus representantes de un informe sobre su clasificación profesional | `peticion-trabajador-representantes-informe-sobre-lab-0888` |
| LAB-0891 | Escrito que promueve la recusación de un magistrado en el proceso laboral | `escrito-promueve-recusacion-magistrado-proceso-laboral-lab-0891` |
| LAB-0895 | Petición de sustituir al depositario de los bienes embargados | `peticion-sustituir-depositario-bienes-embargados-lab-0895` |
| LAB-0906 | Petición de aclaración de sentencia en el proceso laboral | `peticion-aclaracion-sentencia-proceso-laboral-lab-0906` |
| LAB-0908 | Petición de suspensión de los actos de conciliación y juicio | `peticion-suspension-actos-conciliacion-juicio-lab-0908` |
| LAB-0915 | Incidente de no readmisión tras sentencia de despido improcedente | `incidente-no-readmision-tras-sentencia-despido-lab-0915` |
| LAB-0918 | Petición de designación de abogado del turno de oficio | `peticion-designacion-abogado-turno-oficio-lab-0918` |
| LAB-0929 | Petición del demandante de más plazo para desalojar la vivienda vinculada al contrato | `peticion-demandante-mas-plazo-desalojar-vivienda-lab-0929` |
| LAB-0931 | Petición de aplazamiento para devolver el anticipo reintegrable | `peticion-aplazamiento-devolver-anticipo-reintegrable-lab-0931` |
| LAB-0934 | Petición de adjudicación en pago de los bienes embargados | `peticion-adjudicacion-pago-bienes-embargados-lab-0934` |
| LAB-0936 | Petición de administración o intervención judicial de la empresa ejecutada | `peticion-administracion-intervencion-judicial-empresa-lab-0936` |
| LAB-0938 | Impugnación de la minuta en la jura de cuentas por incluir partidas indebidas | `impugnacion-minuta-jura-cuentas-incluir-partidas-lab-0938` |
| LAB-0939 | Impugnación por excesiva de la minuta en la jura de cuentas | `impugnacion-excesiva-minuta-jura-cuentas-lab-0939` |
| LAB-0942 | Petición del trabajador al tribunal para que requiera su readmisión tras el despido nulo | `peticion-trabajador-tribunal-requiera-readmision-tras-lab-0942` |
| LAB-0943 | Minuta de honorarios del abogado para su inclusión en las costas | `minuta-honorarios-abogado-inclusion-costas-lab-0943` |
| LAB-0953 | Petición de ampliación de la papeleta de conciliación ante el SMAC | `peticion-ampliacion-papeleta-conciliacion-ante-smac-lab-0953` |
| LAB-0956 | Petición de acto preparatorio para que el futuro demandado declare sobre su personalidad | `peticion-acto-preparatorio-futuro-demandado-declare-lab-0956` |
| LAB-0969 | Petición de aclaración de una sentencia dictada por una Sala de lo Social | `peticion-aclaracion-sentencia-dictada-sala-lo-social-lab-0969` |
| LAB-0970 | Petición de aclaración de una sentencia del Tribunal de Instancia, Sección de lo Social | `peticion-aclaracion-sentencia-tribunal-instancia-lab-0970` |
| LAB-0971 | Petición de acto preparatorio para examinar los libros y cuentas del futuro demandado | `peticion-acto-preparatorio-examinar-libros-cuentas-lab-0971` |
| LAB-0972 | Petición de examen anticipado de testigos una vez iniciado el proceso | `peticion-examen-anticipado-testigos-vez-iniciado-lab-0972` |
| LAB-0973 | Petición de citación de testigos al juicio y de aportación de documentos | `peticion-citacion-testigos-juicio-aportacion-documentos-lab-0973` |
| LAB-0977 | Petición al SMAC de nombramiento de representante común de los demandantes | `peticion-smac-nombramiento-representante-comun-lab-0977` |
