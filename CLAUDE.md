# Mis Nóminas — instrucciones para Claude

Se trabaja **solo con el artefacto** Mis Nóminas y con los datos guardados en él: https://claude.ai/artifact/Qb1EMBahm4KKFzC3NM413z
- Para cambiar la página, léela primero con la herramienta Artifact.
- La app de iPhone (Expo) y Supabase ya no existen; no los vuelvas a crear salvo que lo pida.

## Datos

Están en la base de datos del artefacto, en la colección `docs`. Solo la persona dueña del artefacto los lee y escribe. Se leen y se escriben con la herramienta `ArtifactData` (`url` del artefacto, `collection: "docs"`).

Ids:
- `n-AAAA-MM-tipo`: nóminas
- `cua-AAAA-MM`: calendario de la empresa
- `cal-AAAA-MM`: resumen de Google Calendar
- `mes-AAAA-MM`: horarios de RED
- `pc-…`: Por cobrar
- `pcx-…`: apuntes automáticos que el usuario borró
- `irpf-AAAA`: certificado de retenciones del Ayuntamiento (dinerarias, retenciones, especie, planPensiones, gastosDeducibles); se compara en la pestaña Anual
- `ajustes`

## Cuando el usuario sube una nómina, el calendario o un certificado al chat

Guárdalo tú directamente en el artefacto.

1. Lee el PDF o la imagen. El calendario se lee mejor como imagen, por los colores.
2. Escribe el JSON de cada documento en el scratchpad:
   - **Nómina** (`n-AAAA-MM-mensual`): el formato de `PROMPT` del artefacto, con `codigo` en cada devengo (74, 75, 76, 85, 212, 721, 3551, 3555, 3575…).
   - **Calendario de la empresa** (`cua-AAAA-MM`): `{"dias":[{"dia":1,"turno":"MT"|"TN"|"","reten":"R1","red":true,"horarioRed":null,"festivo":false,"baja":false,"vacaciones":false,"texto":"…"}],"notas":"…"}`.
3. Antes de escribir, lee con `ArtifactData` lo que ya hay: el usuario también mete y borra datos desde el artefacto. Escribe con `batch`, y pon `if_version` en los documentos que ya existen. No pises sus cambios.
4. **RED:** por cada día con RED del calendario de la empresa sin horario escrito, mira ese día en Google Calendar. Está en el calendario "RED" y el horario va en el título, por ejemplo "RED SSMM 22-06". Guárdalo en `mes-AAAA-MM` como `{"red":{"AAAA-MM-DD":"22-06"}}`. Si Google no lo tiene, pregunta; no lo supongas.
5. **Por cobrar:** al guardar una nómina, compárala con lo trabajado el mes anterior (calendario + Google) y con las nóminas anteriores. **Apunta tú** cada pendiente en `pc-auto-<mes trabajado>-<código>` (`{tipo,nombre,fecha,importe,nota,estado:"pendiente",origen:"control",creado}`):
   - pluses calculados (74, 76, 85, 721, 3551, 212) que falten o vengan de menos;
   - **conceptos que vienen todos los meses** y esta vez no (por ejemplo 75 rotación o 3575 gratificación seg. ciudadana).

   Revisa también los pendientes que ya hay:
   - Si esta nómina los paga, márcalos con `estado:"cobrado"` y `cobradoEn:"<mes año>"`.
   - Pueden llegar con meses de retraso: los RED de octubre de 2026 quizá lleguen en enero o febrero de 2027.
   - La clave 212 se usa para varias cosas. Si no está claro qué paga, pregunta.
   - **Atrasos:** cuando una nómina paga de más en un código y eso cubre un pendiente de un mes anterior, apúntalo en ese pendiente como abono, igual que hace el botón de Revisar: `abonos:[{importe, nomina:"AAAA-MM", code:"212"}]`, `importeInicial` (lo que se debía al principio) e `importe` (lo que queda). Si ya no queda nada: `estado:"cobrado"`, `cobradoEn:"<mes año>"` e `importe` = `importeInicial`. Así la app descuenta ese dinero del mes de la nómina y no lo cuenta dos veces.

   El artefacto hace lo mismo él solo al abrirlo (desde octubre de 2026). No recrea lo que el usuario borró (`pcx-`).
6. Dile al usuario qué has guardado, los totales y qué queda pendiente.

Reglas: no supongas horarios de RED ni días de baja que no estén escritos; pregunta. Si un mes ya existía, se sustituye.
