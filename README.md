# Proceso laboral: conciliación, demandas y escritos — Escritos de trámite II

> Plugin `formularios-laboral-tramite-2` · **48 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para litigar en lo social: papeleta de conciliación ante el SMAC, reclamación previa, demandas (cantidad, reconocimiento de derechos, relación laboral, tutela), otrosíes, prueba, poder apud acta, acumulación y escritos de trámite ante la Sección de lo Social. Los recursos y la ejecución están en `formularios-recursos-y-ejecucion-laboral`.

Esta parte reúne: **Escritos de trámite II**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-laboral-tramite-2:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-laboral-tramite-2
/plugin install formularios-laboral-tramite-2@formularios-laboral-tramite-2
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-laboral-tramite-2`.

## Otras partes de esta colección

Los formularios de «Proceso laboral: conciliación, demandas y escritos» están repartidos en varios plugins. Instala los que necesites:

- [formularios-laboral](https://github.com/DerechoVirtual/formularios-laboral): Demandas y solicitudes y Contestaciones y oposiciones
- [formularios-laboral-tramite-1](https://github.com/DerechoVirtual/formularios-laboral-tramite-1): Escritos de trámite I
- [formularios-laboral-comunicaciones-y-actas](https://github.com/DerechoVirtual/formularios-laboral-comunicaciones-y-actas): Comunicaciones y cartas y Actas, estatutos y escrituras

## Formularios

Este plugin trae 48 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-laboral-tramite-2:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
