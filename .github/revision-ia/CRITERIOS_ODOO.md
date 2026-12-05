# Criterios de revisión de PR (Odoo, Grow It)

Fuente única de criterios para los dos revisores automáticos (Claude y Gemini).
Revisa solo las líneas cambiadas del PR. No comentes estilo, formato ni nombres:
de eso se encarga flake8. Comenta solo problemas verificables en el código, con
la línea exacta y la corrección propuesta. Nada de "revisa", "confirma" o "verifica".

Severidad: 🔴 bloquea el merge · 🟠 corregir antes del merge · 🟡 mejora · 🟢 menor.

## 1. Seguridad (🔴 salvo que se indique)
- SQL armado con `%`, `.format()`, f-string o `+` dentro de `cr.execute` /
  `env.cr.execute`. Los valores van como parámetros (`cr.execute(sql, params)`);
  nombres de tabla o columna, con `psycopg2.sql.Identifier` o una lista cerrada.
- `sudo()` sin una razón clara en el código, sobre todo en controladores, en
  métodos llamados desde RPC o cuando el resultado vuelve al usuario.
- Controladores `http.route` con `auth='public'` o `auth='none'`, o `csrf=False`,
  que lean o escriban datos sin validar quién llama.
- Modelos nuevos sin líneas en `ir.model.access.csv`, o reglas `ir.rule` que no
  respetan `company_ids` (multicompañía).
- `t-raw`, `Markup()` o `|safe` con datos que escribe el usuario (XSS).
- `safe_eval` / `eval` / `exec` con datos externos; secretos, claves o
  certificados (e-CF) escritos en el código o en los logs.
- Métodos públicos (sin `_` al inicio) que cambian datos sensibles y quedan
  expuestos por RPC sin chequeo de permisos.

## 2. Rendimiento (🟠)
- `search`, `browse`, `read`, `write`, `create` o `search_count` dentro de un
  bucle sobre registros (N+1). Agrupar con un solo `search`, `read_group`,
  `mapped` o `create` por lotes (`create([vals, ...])`).
- `write` registro por registro cuando se puede escribir el conjunto completo.
- Campos `compute` sin `@api.depends` correcto (faltan o sobran dependencias),
  o `store=True` sobre dependencias que cambian mucho sin necesidad.
- `search([])` sin dominio ni `limit` en tablas grandes (`account.move`,
  `account.move.line`, `pos.order`).
- `sudo()` o `with_context` dentro de bucles; `invalidate_cache`/`flush` sin motivo.
- SQL directo que salta el ORM sin `flush` previo (lee datos viejos) o sin
  invalidar la caché después de escribir.

## 3. Lógica de negocio y corrección (🔴/🟠)
- Comprobantes fiscales (NCF / e-CF): secuencia, tipo de documento, fechas de
  vencimiento, notas de crédito/débito que referencian el comprobante original,
  y que un comprobante ya emitido no se pueda renumerar ni duplicar.
- Impuestos, retenciones (ITBIS, ISR) y redondeos: usar `currency.round` /
  `float_compare` / `float_is_zero`, nunca `==` entre floats ni `round()`.
- Multimoneda y multicompañía: montos en la moneda correcta, `company_id`
  consistente entre documento, diario, impuestos y cuentas.
- Estados: transiciones que se saltan validaciones (`action_post`, cancelación,
  reversión), o `write({'state': ...})` directo que evita la lógica del modelo.
- `super()` olvidado en overrides de `create`, `write`, `unlink`,
  `_post`, `action_post`; `create` que no maneja una lista de vals.
- Excepciones tragadas (`except Exception: pass`) o `UserError` donde debería
  ser `ValidationError`; mensajes sin `_()` para traducción.
- Cambios que rompen datos existentes sin script de migración.

## 4. Arquitectura (🟡 salvo que cause un error)
- Lógica de negocio en controladores o vistas en vez de en el modelo.
- Herencia mal elegida (`_inherit` vs `_inherits`, copiar un método entero en
  vez de extenderlo con `super()`).
- Dependencias nuevas en `__manifest__.py` que no hacen falta o que faltan.
- Cambios que solo funcionan en una versión de Odoo distinta a la del repo.

## Resumen final
Cierra con un resumen breve: veredicto (listo / corregir antes del merge),
lista de 🔴 y 🟠, y nada más. No apruebes ni pidas cambios formalmente: solo comenta.
