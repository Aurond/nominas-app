# Mis Nóminas — instrucciones para Claude

El usuario usa el artefacto (abajo). También hay una app de Expo en `app/` con datos en Supabase (tabla `nominas`), que ya no es la principal.

## Dónde están los datos: el artefacto

El usuario trabaja con el **artefacto** Mis Nóminas: https://claude.ai/artifact/Qb1EMBahm4KKFzC3NM413z (fuente: el HTML publicado; léelo con la herramienta Artifact antes de cambiarlo).
Sus datos están en la base de datos del artefacto, colección `docs` (solo la dueña o el dueño lee y escribe). Se leen y escriben con la herramienta `ArtifactData` (`url` del artefacto, `collection: "docs"`). Los ids son los mismos que en la app: `n-AAAA-MM-tipo`, `cua-AAAA-MM`, `cal-AAAA-MM`, `mes-AAAA-MM`, `pc-…`, `pcx-…` (apuntes automáticos que el usuario borró), `irpf-AAAA` (certificado de retenciones del Ayuntamiento: dinerarias, retenciones, especie, planPensiones, gastosDeducibles; se compara en la pestaña Anual), `ajustes`.
La app de Expo y Supabase (`herramientas/guardar.py`) ya no son la fuente principal; no escribas ahí salvo que lo pida.

## Cuando el usuario sube una nómina o el calendario al chat

Guárdalo tú directamente en el artefacto (no le mandes a subirlo en la app).

1. Lee el PDF o la imagen. El calendario se lee mejor como imagen (colores).
2. Escribe el JSON de cada documento en el scratchpad con el formato de la app:
   - **Nómina** (`n-AAAA-MM-mensual`): el formato de `PROMPT` del artefacto, con `codigo` en cada devengo (74, 75, 76, 85, 212, 721, 3551, 3555, 3575…).
   - **Calendario de la empresa** (`cua-AAAA-MM`): `{"dias":[{"dia":1,"turno":"MT"|"TN"|"","reten":"R1","red":true,"horarioRed":null,"festivo":false,"baja":false,"vacaciones":false,"texto":"…"}],"notas":"…"}`.
3. Antes de escribir, lee con `ArtifactData` lo que ya hay (`get`/`list`): el usuario también mete datos desde el artefacto. Escribe con `batch` y `if_version` en los documentos que ya existen. No pises lo que haya cambiado él.
4. **RED:** por cada día con RED del calendario de la empresa sin horario escrito, mira ese día en Google Calendar (calendario "RED"; el horario está en el título, p. ej. "RED SSMM 22-06") y guárdalo en `mes-AAAA-MM` → `{"red":{"AAAA-MM-DD":"22-06"}}`. Si Google no lo tiene, pregunta; no lo supongas.
5. **Por cobrar:** al guardar una nómina, compárala con lo trabajado el mes anterior (calendario + Google) y con las nóminas anteriores, y **apunta tú** cada pendiente en `pc-auto-<mes trabajado>-<código>` (`{tipo,nombre,fecha,importe,nota,estado:"pendiente",origen:"control",creado}`):
   - pluses calculados (74, 76, 85, 721, 3551, 212) que falten o vengan de menos;
   - **conceptos que vienen todos los meses** y esta vez no (p. ej. 75 rotación, 3575 gratificación seg. ciudadana).
   Revisa también los pendientes que ya hay: si esta nómina los paga, márcalos `estado:"cobrado"`, `cobradoEn:"<mes año>"`. Pueden llegar con meses de retraso (los RED de octubre de 2026 quizá en enero o febrero de 2027). La clave 212 se usa para varias cosas: si no está claro qué paga, pregunta.
   El artefacto hace lo mismo solo al abrirlo (desde octubre de 2026), y no recrea lo que el usuario borró (`pcx-`).
6. Dile al usuario qué has guardado, los totales y qué queda pendiente.

Reglas: no supongas horarios de RED ni días de baja que no estén escritos; pregunta. Si un mes ya existía, se sustituye.

## Publicar cambios de la app

Un push a `main` que toque `app/` publica solo con la Action **App (EAS Update)**. Enlace de Expo Go: `exp://u.expo.dev/1ff2af4a-a0e2-42b7-9c2f-13e4d868acc9?channel-name=main`.
