# 🔐 Informe de seguridad del showcase — GestorIA

**Fecha:** 2026-06-02
**Repositorio de origen:** privado
**Repositorio público:** `GestorIA-showcase`
**Demo pública:** `gestoria-demo` (GitHub Pages)

---

## Clasificación de riesgo de copia

| Nivel | **BAJO** ✅ |
|---|---|
| Justificación | El showcase y la demo solo exponen propuesta de valor, funcionalidades de alto nivel y una maqueta SVG con datos ficticios. El producto es una aplicación web de página única cuyo HTML/CSS/JS y la lógica de cálculo (IVA, IRPF, nóminas) **no se publican**. La idea es replicable; la implementación no se entrega. |

> ⚠️ **Nota importante:** el repositorio de origen es una **aplicación web de página única** (HTML/CSS/JS). Su código es directamente legible si se publica. Por eso es **crítico** mantener el repositorio de origen privado y **no** publicar nunca los ficheros `GestorIA.html`, `index.html`, `css/` ni `js/`.

---

## Elementos eliminados respecto al repositorio privado

- ❌ **Todo el código** (HTML/CSS/JS de la app y el servidor Python).
- ❌ **Lógica de cálculo** de IVA, IRPF, nóminas y márgenes.
- ❌ **Estructura de datos** y modelos de cliente/factura/gasto/nómina.
- ❌ **Integración de IA** y prompts.
- ❌ **Quick-start**, comandos y configuración del servidor local.
- ❌ Datos de ejemplo (sectores, categorías y clientes reales si los hubiera).

## Elementos publicados (seguros)

- ✅ Propuesta de valor, beneficios y casos de uso.
- ✅ Funcionalidades a alto nivel.
- ✅ Maqueta SVG del dashboard **con datos ficticios**.
- ✅ Arquitectura conceptual de 4 cajas.

---

## Riesgos detectados y mitigación

| Riesgo | Mitigación |
|---|---|
| App de página única → código legible si se publica | **No se publica ningún fichero de la app.** Solo descripción y maqueta. |
| Fuga de lógica de cálculo fiscal | No se describe ninguna fórmula ni regla. |
| Datos reales en capturas | No hay capturas reales; maqueta SVG con datos ficticios. |
| Secretos / claves de IA | No se copia ninguna clave. La demo es estática. |

---

## Nivel de exposición

- **Código:** nulo. · **Lógica de cálculo:** nula. · **Superficie de ataque de la demo:** nula (estática).

## Posibilidad de ingeniería inversa

**Muy baja**, siempre que el repositorio de origen permanezca privado.

---

## Auditoría final

> *"¿Podría un desarrollador reconstruir este producto a partir de esta información?"*

**No.** Podría replicar la idea de una app de gestión, pero tendría que implementar toda la lógica, los cálculos fiscales y la IA desde cero.

## Recomendaciones

- **Mantener el repositorio de origen privado** (es una app de página única; su código sería visible).
- No publicar nunca los ficheros HTML/CSS/JS ni el servidor.
- Si se añaden capturas reales, usar datos ficticios.
