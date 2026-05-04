# 💰 FinanzApp — Control de Finanzas Personales

Aplicación web para registrar, visualizar y analizar ingresos y gastos personales. Diseñada para estudiantes y personas naturales que quieren llevar un control claro de sus finanzas sin complicaciones.

---

## Descripción

FinanzApp permite registrar transacciones (ingresos y gastos), categorizar cada movimiento, visualizar el balance en tiempo real y controlar un presupuesto mensual de gastos. Todo funciona en el navegador, sin servidor ni base de datos.

---

## Funcionalidades

- **Formulario completo** con 6 campos: tipo (select), descripción (texto), monto (número CLP), categoría (select), fecha y email de contacto
- **Validaciones avanzadas**: regex para email, rango de fecha (no futura, máximo 2 años atrás), monto entero positivo hasta $100.000.000
- **Registrar, editar y eliminar** transacciones con feedback visual
- **Filtros por tipo** (todos / ingresos / gastos) + **búsqueda en tiempo real** con resaltado de coincidencias
- **Métricas en tiempo real**: total ingresos, total gastos, balance
- **Gráfico de barras** de gastos por categoría (DOM puro)
- **Barra de presupuesto mensual** con alertas de color (verde / amarillo / rojo)
- **Exportación CSV** compatible con Excel (BOM UTF-8 incluido)
- **Prevención de XSS**: cero `innerHTML` con datos del usuario
- 5 transacciones de demo precargadas

---

## Tecnologías

- HTML5 semántico (sin frameworks)
- CSS3: variables, grid, animaciones keyframes, responsive mobile-first
- JavaScript Vanilla ES2021+ (`crypto.randomUUID`, `toLocaleString`, `TreeWalker`)
- Google Fonts: Inter + Syne

---

## Instalación

```bash
git clone https://github.com/usuario/finanzapp.git
cd finanzapp
# Abrir index.html en Chrome o Firefox — sin servidor requerido
```

---

## Despliegue

GitHub Pages: `https://usuario.github.io/finanzapp/`

---

## Estructura

```
finanzapp/
├── index.html    ← App completa (HTML + CSS + JS autocontenido)
├── README.md     ← Este archivo
└── USO_IA.md     ← Documentación de uso de IA (requerido por rúbrica)
```

---

## Uso de IA — Resumen

Se utilizó Claude (Anthropic) en 3 momentos específicos:

1. **Validación de monto y fecha** — generación de lógica con parseInt + rangos de Date
2. **Refactorización para prevenir XSS** — patrón `createElement + textContent`
3. **Búsqueda y resaltado seguro** — técnica `TreeWalker + splitText` sin innerHTML

Ver detalles completos en [`USO_IA.md`](./USO_IA.md).

---

## Cobertura de la rúbrica

| Criterio | Implementación |
|----------|---------------|
| Formulario 3+ campos con validaciones y sanitización | ✅ 6 campos, regex, rangos, sanitizarTexto() |
| Manipulación DOM: mostrar / actualizar / eliminar | ✅ renderizarLista(), editarTransaccion(), eliminarTransaccion() |
| Funciones modulares y reutilizables | ✅ validarCampo(), aplicarFeedback(), crearItemTx(), filtrarTransacciones(), resaltarTexto(), actualizarStats(), actualizarGrafico(), actualizarPresupuesto(), exportarCSV() |
| Seguridad XSS — sin innerHTML con datos de usuario | ✅ solo createElement + textContent en toda la renderización |
| Evidencia de IA con prompts + mejoras | ✅ 3 prompts documentados en HTML y USO_IA.md con comentarios inline |
| UI/UX responsive + extras | ✅ Gráfico, presupuesto, filtros, búsqueda, export CSV, animaciones |
