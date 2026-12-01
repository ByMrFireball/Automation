# Automation · Pruebas E2E con WebdriverIO + Cucumber

Suite de pruebas end-to-end escrita en TypeScript con **WebdriverIO** y **Cucumber (BDD)**, usando el patrón **Page Object**.

## Qué prueba

| Feature | Escenarios |
| ------- | ---------- |
| `login.feature` | Login exitoso y fallido en un sitio de práctica (*The Internet*), con `Scenario Outline` y tabla de ejemplos |
| `BusquedaVuelo.feature` | Búsqueda de vuelos en el sitio de una aerolínea: origen, destino, fechas de ida y vuelta y número de pasajeros |
| `SeleccionVuelo.feature` | Selección de vuelo directo o de mejor precio, tarifa básica y vuelo de regreso, con 5 combinaciones en la tabla de ejemplos |

## Estructura

```
features/
├── *.feature             # Escenarios en Gherkin
├── step-definitions/     # Implementación de los pasos
└── pageobjects/          # Un Page Object por pantalla, con una clase base Page
```

## Conceptos aplicados

- **BDD**: escenarios legibles para negocio en Gherkin, separados de la implementación.
- **Page Object Model**: los selectores y acciones de cada pantalla viven en su propia clase, así que un cambio de UI se corrige en un solo lugar.
- **Data-driven testing**: `Scenario Outline` + `Examples` para correr el mismo flujo con distintos datos.

## Cómo correrlo

El repositorio contiene los escenarios, los pasos y los Page Objects. Para ejecutarlos, crea un proyecto WebdriverIO con el framework Cucumber y TypeScript y copia la carpeta `features/`:

```bash
npm init wdio@latest .   # elegir: E2E, Cucumber, TypeScript
npx wdio run ./wdio.conf.ts
```
