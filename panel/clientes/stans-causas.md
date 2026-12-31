# STANS Causas (folio-penal)

> **Resumen (12/12/2026):** Proyecto muy sólido y cuidado. Revisado el repo `nordinw1ork/folio-penal` v0.5.0.
> Hecho en una rama aparte el primer «siguiente paso» (modelo por defecto Opus 5.5 + aviso de retención en Ajustes),
> con tests y typecheck en verde. **Lo urgente para Nordin:** (1) decidir si confirma el cambio de modelo por defecto
> —antes el despacho había elegido Fable a propósito— y revisar/fusionar la rama; (2) probar con una causa real;
> (3) el instalador de Windows hay que probarlo tú en Windows (aquí no se puede).

- **Qué es:** app de escritorio para consultar causas penales (Electron, repo `nordinw1ork/folio-penal`).
- **Dónde vive:** repositorio privado `nordinw1ork/folio-penal`.
- **Qué significa mejorar aquí:** avanzar funciones, dejar todo probado y diferenciarse de la competencia.
- **Acceso que tiene el agente:** repositorio de Nordin (puede dejar ramas preparadas).

## Siguientes pasos
- [x] Cambiar el modelo por defecto a Opus 5.5 y avisar en Ajustes del tiempo de retención de datos. → **Hecho en la rama `agente/stans-causas-2026-12-12`** (pendiente de que Nordin la revise y, si le vale, la fusione).
- [ ] **PARA NORDIN:** confirmar el cambio de modelo. El README decía que Fable 5.1 era «decisión del despacho». Si esa decisión sigue en pie, dímelo y lo revierto.
- [ ] **PARA NORDIN:** probar un escrito y la cronología con una causa real (necesita documentos reales; yo no los tengo).
- [ ] **PARA NORDIN:** probar el instalador de Windows (`npm run dist:win`) en un equipo Windows. Aquí no puedo generar ni probar el `.exe` con garantías.
- [ ] (Propuesta) Automatizar en CI al menos `npm test` y `npm run typecheck` en cada push, para no depender de probarlo a mano.

## Historial de revisiones
<!-- el agente añade aquí cada ronda, la más reciente arriba -->

### 31/12/2026 — Séptima ronda (sin novedades)
Sin cambios (`folio-penal` igual, rama sin fusionar). Todo sigue pendiente de ti (ver 17/12).

### 28/12/2026 — Sexta ronda (sin novedades)
Sin cambios (`folio-penal` igual, rama sin fusionar). Todo sigue pendiente de ti (ver 17/12).

### 24/12/2026 — Quinta ronda (sin novedades)
Sin cambios (`folio-penal` igual, rama sin fusionar). Quinta ronda seguida sin nada que revisar; además es festivo. Todo sigue pendiente de ti (ver 17/12). Sugerencia: pausa la tarea programada hasta la vuelta de vacaciones.

### 21/12/2026 — Cuarta ronda (sin novedades)
Igual que las dos anteriores: `folio-penal` sin cambios y la rama `agente/stans-causas-2026-12-12` sin fusionar. Sigue todo pendiente de ti (ver 17/12). No pauso yo la tarea programada; si quieres pararla hasta que haya algo que revisar, dímelo y te digo cómo, o hazlo tú desde tus tareas programadas.

### 17/12/2026 — Tercera ronda (sin novedades)
Igual que el 14/12: el repo `folio-penal` no ha cambiado y la rama `agente/stans-causas-2026-12-12` sigue **sin fusionar**. Nada nuevo que hacer por mi parte.

**Nota honesta:** llevamos tres rondas seguidas sin novedades porque todo lo pendiente depende de ti (revisar la rama, probar con una causa real, probar el instalador de Windows). La revisión dos veces por semana no aporta nada nuevo mientras siga así. Cuando puedas, o bien me das pie en alguno de esos puntos, o si prefieres, pausa la tarea programada hasta que haya algo que mirar (puedes decírmelo y te explico cómo).

### 14/12/2026 — Segunda ronda (sin novedades)
Revisado de nuevo el repo `folio-penal`: **no ha cambiado nada** desde la ronda anterior (sigue en el mismo commit) y **mi rama `agente/stans-causas-2026-12-12` sigue sin fusionar**. No hay código nuevo que revisar ni cambios nuevos que preparar hoy.

Sigue todo pendiente de ti, por orden:
1. **Revisar y decidir sobre la rama `agente/stans-causas-2026-12-12`** (cambio de modelo por defecto a Opus 5.5 + aviso de retención). Si te vale, fusiónala; si prefieres mantener Fable, dímelo y la revierto.
2. **Probar con una causa real** (un escrito y la cronología). Necesito que lo hagas tú: no tengo documentos reales.
3. **Probar el instalador de Windows** en un equipo Windows.
4. (Propuesta, si te parece) montar CI con `npm test` + `npm run typecheck`. Lo preparo en una rama cuando me digas.

### 12/12/2026 — Primera ronda

**Qué está bien (y es mucho):**
- La arquitectura de privacidad es el punto fuerte y está muy bien pensada: la ventana de la app tiene bloqueada toda conexión externa; solo el proceso principal sale, y únicamente a `api.anthropic.com`, `www.boe.es` y la colección de jurisprudencia. Antes de enviar nada a la IA se seudonimizan nombres, DNI/NIE, teléfonos, correos, IBAN, matrículas e IMEI, y cada envío queda registrado en el panel Privacidad. Para un despacho penal esto es justo lo que diferencia el producto.
- Fuses de Electron activados (`runAsNode` off, `onlyLoadAppFromAsar`, etc.): buena base de seguridad.
- Cada cita que genera la IA se comprueba carácter a carácter contra el documento original, y los artículos citados se contrastan con el BOE. Eso reduce mucho el riesgo de que la IA «se invente» cosas, que es el miedo número uno de un abogado.
- Los cálculos sensibles (recuentos de enlaces, fechas imposibles, hashes, cadena de custodia) se hacen en local con reglas fijas, no se delegan a la IA.
- Cobertura de tests del núcleo buena: **47 pruebas, todas en verde**, incluidas las de seudonimización, pericial y verificación de citas. El `typecheck` también pasa limpio.

**Qué mejoraría (para Nordin, por orden):**
1. **No hay CI.** Todo se prueba a mano. Un GitHub Actions que corra `npm test` y `npm run typecheck` en cada push evitaría que se cuele una rotura. Lo puedo preparar en una rama si quieres.
2. **El e2e y el instalador dependen de una sola máquina.** El `e2e` pide macOS y `dist:win` pide Windows. Conviene dejar claro en el README qué se prueba en cada sistema (ya lo dice en parte) y, a futuro, build de Windows en CI.
3. **La lectura de exportaciones reales de Cellebrite/XAMN sigue sin probar** (lo dice el propio README): faltan muestras. Es un riesgo conocido; cuando tengas una exportación real de ejemplo, es la prueba más valiosa que queda pendiente.
4. **Aviso de firma de código.** El instalador no va firmado y Windows muestra «Windows protegió su PC». Está documentado, pero de cara a vender a despachos, una firma de código (certificado) daría mucha más confianza. Es una decisión de coste, no de código.

**Siguientes pasos priorizados:** ver la lista de arriba. Lo primero y más barato es el CI; lo más importante para la calidad es probar con una causa real y con una exportación forense real.

**Cambio dejado preparado (rama `agente/stans-causas-2026-12-12`, sin PR):**
- Modelo por defecto cambiado de **Fable 5.1** a **Opus 5.5** (`src/main/ia.ts`, `src/main/main.ts`).
- En **Ajustes** ahora se muestra la política de **retención de datos del modelo seleccionado** (antes solo había un aviso para Fable). Cada modelo lleva su texto de retención.
- `README.md` actualizado para reflejar el nuevo modelo por defecto.
- La migración de arranque respeta una elección distinta ya guardada (p. ej. Sonnet): solo pasa a Opus los equipos nuevos o los que seguían en el Fable que antes se ponía por defecto.
- **Ojo (PARA NORDIN):** el README decía que Fable 5.1 era «decisión del despacho (nov-2026)». He hecho el cambio porque figura como «siguiente paso» en esta ficha, pero **no lo publico**: queda en la rama para que lo confirmes. Opus 5.5 además sale **más barato** que Fable (4/20 frente a 10/50 USD por millón) y **sí admite retención cero**, lo que encaja con la privacidad del producto. Verifica tú la parte de retención antes de darla por buena con un cliente.
- Comprobado tras el cambio: `npm run typecheck` ✅, `npm test` (47/47) ✅, `npm run build` ✅.
