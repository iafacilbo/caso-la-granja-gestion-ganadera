🇺🇸 [English](README.md) | 🇪🇸 Español

# Caso La Granja: rediseño de una app de gestión ganadera

> *EN: Case study — redesign and second version of a daily-use cattle ranch management app (26 screens): price per kilo, auditable figures down to each entry, herd reconciliation, offline mode, server-verified roles, stocking rate per paddock, fire/rain map and an assistant (Ionic 8, Angular 18, Firebase/Firestore, Chart.js, PWA).*

**Rediseñé una app de uso diario para una estancia ganadera boliviana y la llevé a una segunda versión que pasó de ser "un libro de caja con anexos" a un sistema que responde preguntas de producción.**

![Ionic 8](https://img.shields.io/badge/Ionic%208-3880FF?style=flat-square&logo=ionic&logoColor=white) ![Angular 18](https://img.shields.io/badge/Angular%2018-DD0031?style=flat-square&logo=angular&logoColor=white) ![Firebase / Firestore](https://img.shields.io/badge/Firebase%20%2F%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) ![PWA offline](https://img.shields.io/badge/PWA%20offline-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

> **Nota:** proyecto desarrollado para un cliente privado. Este repositorio documenta el caso sin código fuente ni datos reales. **Todas las capturas provienen del entorno de demostración con datos ficticios.**

Período: noviembre – diciembre de 2026.

---

## Problema

- La app registraba cuánto dinero entraba, pero **no cuántos kilos salían del campo**: no había precio por kilo.
- Las cifras del tablero no se podían auditar ni coincidían con el banco.
- Un faltante de cabezas era indistinguible de un error al contar.
- **Sin señal la app abría vacía**, justo donde más se necesita: en el campo.
- Cualquier usuario podía borrar años de registros y había un secreto expuesto en el código del navegador.

## Solución

Trabajo por **olas**, cada una desplegada y verificada antes de la siguiente:

**Ola 0 — Base confiable**
- Persistencia offline de Firestore con franja de "sin conexión".
- Perfiles Lectura / Administrador / Gerente con **reglas de seguridad en el servidor**.
- Bitácora *append-only*: quién cambió qué, cuándo y qué decía antes.
- Eliminación del secreto expuesto y consultas filtradas en el servidor.

**Ola 1 — Producción**
- **Precio por kilo** de venta y compra (los derivados se calculan, nunca se guardan).
- Saldo de apertura por gestión para que el saldo coincida con el banco.
- **Conciliación del rodeo**: anterior + nacimientos + compras − ventas − muertes − consumo ≟ contado; si faltan datos lo dice, no inventa un cuadre.
- Costos agrupados por concepto, responsable, cuenta y estancia, desplegables hasta cada asiento.

**Además:** carga animal por potrero, **mapa de focos de incendio y lluvia** cerca de cada estancia (datos satelitales públicos), alertas y un asistente conversacional para registrar operaciones.

## Arquitectura

```mermaid
flowchart LR
    U["Usuarios<br/>Lectura · Admin · Gerente"] --> APP["Ionic 8 + Angular 18<br/>PWA"]
    APP <-->|"caché offline"| FS[("Cloud Firestore")]
    FS --- RG["Reglas de seguridad<br/>por perfil (servidor)"]
    APP --> CALC["Módulos de cálculo puros<br/>hacienda · rodeo · tablero"]
    APP --> BIT["Bitácora append-only"]
    APP --> MAPA["Mapa fuego/lluvia<br/>datos satelitales públicos"]
    VER["Verificadores: navegador real +<br/>contraste en Python + ataque REST"] -.comprueban.-> APP
    VER -.comprueban.-> RG
```

## Capturas (antes → después, entorno de demostración)

| Antes | Después |
|---|---|
| ![Menú anterior](docs/capturas/login-antes-1440.png) | ![Nuevo tablero](docs/capturas/ola0-tablero-1440.png) |
| ![Gráfico anterior](docs/capturas/graficos-ingresoegreso-antes-1440.png) | ![Mapa de estancias](docs/capturas/mapa-completo-1440.png) |
| ![Ingresos y egresos antes](docs/capturas/ingresos-egresos-antes-1440.png) | ![Ingresos y egresos después](docs/capturas/ingresos-egresos-despues-1440.png) |

| Asistente | Modo sin conexión (móvil) | Alertas de incendio (móvil) |
|---|---|---|
| ![Asistente](docs/capturas/v3-asistente-1440.png) | ![Sin conexión](docs/capturas/ola0-sin-conexion-390.png) | ![Alertas](docs/capturas/alertas-390.png) |

## Resultados

- **76 comprobaciones automatizadas, 0 fallas** (informe de avance del 2 de diciembre de 2026): scripts que aprietan los botones en un navegador real, contraste de cada cifra contra un cálculo independiente en Python y ataques por API REST a las reglas de seguridad.
- Olas 0 y 1 terminadas, desplegadas y verificadas en el entorno de demostración, sin tocar producción.
- 5 defectos preexistentes encontrados y corregidos (p. ej. una ruta de administración sin protección que abría ocho pantallas sin sesión).

## Mi rol

Diagnóstico, rediseño de UX de 26 pantallas, desarrollo, reglas de seguridad, verificación automatizada y documentación (a través de IA FACIL BOLIVIA).

## Stack

Ionic 8 · Angular 18 · TypeScript · Firebase (Firestore y reglas de seguridad) · Chart.js · PWA · Python y Node.js (scripts de verificación)

## Derechos

© 2026 Ivan Fabricio Pedraza Araujo. **Todos los derechos reservados.** Este repositorio es un caso de estudio documental: no contiene código fuente, credenciales ni datos del cliente.
