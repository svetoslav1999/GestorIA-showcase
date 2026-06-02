# Arquitectura (vista simplificada)

> Vista **conceptual de alto nivel**. No representa la implementación real ni los detalles internos.

```
   ┌──────────┐
   │ Usuario   │
   └────┬─────┘
        │
   ┌────▼──────────┐
   │ Aplicación web │
   └────┬──────────┘
        │
   ┌────▼──────────┐
   │ Servicios + IA │
   └────┬──────────┘
        │
   ┌────▼──────┐
   │ Datos      │
   └───────────┘
```

## Principios de producto

- **Centralización**: clientes, facturación, gastos, nóminas y documentos en un único lugar.
- **IA como ayudante**: resúmenes y respuestas en lenguaje natural; las claves nunca llegan al navegador.
- **Diseño premium**: interfaz limpia y consistente.

## Lo que NO se documenta aquí (intencionadamente)

- Cálculos internos (IVA, IRPF, nóminas) y reglas de negocio
- Esquema de datos y persistencia
- Endpoints, integraciones y prompts de IA
- Configuración y despliegue

> Mostrar el valor del producto sin mostrar cómo está construido.
