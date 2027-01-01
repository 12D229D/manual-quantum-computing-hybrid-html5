# Plan: manual-quantum-computing-hybrid-html5

> **Directorio:** `manual-quantum-computing-hybrid-html5`  
> **Categoría:** 📚 Manual Técnico / Cómputo Cuántico  
> **Estado:** 🟢 Completado Local (`v1.0.0`)  
> **Fecha de Inicio:** 2026-10-17  
> **Última Actualización:** 2026-10-21  

---

## 📌 Resumen del Subproyecto
`manual-quantum-computing-hybrid-html5` (Manual Interactivo de Computación Cuántica Híbrida y Algoritmos NISQ) es un proyecto de vanguardia para la **Capa 4 de Computación Cuántica Híbrida** del portafolio Future Systems. Aborda problemas de complejidad computacional exponencial (Pedagógico e interactivo (Simulaciones en vivo en JS/WASM)) mediante la integración de algoritmos cuánticos NISQ/FTQC, formulación variacional y distribución de tareas cuánticas-clásicas aprovechando la capa gratuita de **Google Quantum AI** (`Cirq`, `qsim`, `Stim`, `Qualtran`) y procesadores superconductores reales de **IBM Quantum Cloud** (Qiskit Runtime, OpenQASM 3.0).

Manual técnico interactivo y educativo de la Capa 4 de Cómputo Cuántico: fundamentos de Qubits, álgebra de Dirac, puertas, VQE, QAOA, QAE, QKD, Surface Codes y conexión con Google Quantum AI e IBM Cloud.

---

## 🎯 Objetivos Principales
- [x] **Modelado y Formulación Matemática:** Formular el problema en representación cuántica (Operadores de Pauli, QUBO/Ising o circuitos de puertas unitarias).
- [x] **Pre-Simulación Local de Costo Cero (Fase 1 FinOps):** Implementar motor local matricial/vector de estado en JavaScript/WebAssembly para validación de circuitos sin consumo de cuotas.
- [x] **Transpilación e Interoperabilidad OpenQASM 3.0 (Fase 2 FinOps):** Generador y validador de sintaxis OpenQASM 3.0 transpilable tanto para Google Cirq como para IBM Qiskit.
- [x] **Conexión Híbrida con Capa Gratuita (Fase 3 FinOps):** Módulo de orquestación cliente/backend que conecta con la API de IBM Quantum Cloud (`ibm-q/open/main` — 10 min/mes gratis) y Google Quantum AI usando credenciales centralizadas en `docs/resources-learning/.env`.
- [x] **Persistencia y Caché Determinista en SQLite:** Almacenar circuitos, matrices de adyacencia, semillas cuánticas, `job_ids` y vectores de probabilidad en SQLite (`schema.sql`) para reutilización de resultados.
- [x] **Interfaz Gráfica Premium con Sistema HSL:** UI interactiva basada en [`DESIGN.md`](../DESIGN.md) con paleta Cyber-Quantum Dark, microinteracciones, visualización de estados cuánticos y métricas de convergencia.

---

## 🏗️ Arquitectura

- **Patrón Arquitectónico**: Single Page Application (SPA) / Herramienta Modular orientada a componentes desacoplados (*Library Oriented Architecture* - LOA), con ejecución de cómputo reactivo y persistencia determinista en localStorage/SQLite.

```text
manual-quantum-computing-hybrid-html5/
├── index.html              # Interfaz semántica con panel de control, lienzo cuántico y métricas
├── style.css               # Sistema de diseño Cyber-Quantum Dark con variables HSL y glassmorphism
├── app.js                  # Motor cuántico matricial, simulador VQE/QAOA, ZNE, REM, QASM Studio y Quiz
├── README.md               # Manual técnico, formulación matemática y guía de usuario
└── plan.md                 # Bitácora de desarrollo y especificación arquitectónica
```

- **Flujo de datos**:
  1. El usuario configura los parámetros del problema (Ansatz, disparos de muestreo, optimizador, nivel de ruido) en `index.html`.
  2. `app.js` inicializa los operadores Hamiltonianos y parametriza el circuito unitario.
  3. El motor local ejecuta las iteraciones del bucle CPU-QPU calculando el valor esperado de energía y actualizando los ángulos variacionales mediante optimizadores (COBYLA, SPSA o Gradiente).
  4. La UI actualiza en tiempo real los diagramas de energía, distribuciones de probabilidad y la curva de convergencia en Canvas HTML5.
  5. Los módulos interactivos adicionales permiten explorar la Esfera de Bloch, Extrapolación a Ruido Cero (ZNE), Mitigación de Error de Medición (REM), generador de OpenQASM 3.0 y autoevaluación cuántica.

---

## 🧠 Paradigma de Programación

- **Híbrido: Declarativo Cuántico + Orientado a Objetos (POO) + Funcional Reactivo**:
  - **Declarativo Cuántico**: Los circuitos y mediciones se especifican como secuencias unitarias inmutables y grafos de operaciones.
  - **POO**: Clases y módulos encapsulados para modelar estados cuánticos, operadores hermíticos, transpiladores y adaptadores de hardware.
  - **Funcional Reactivo**: Flujo unidireccional de datos para transformación de amplitudes de probabilidad y actualización de interfaces.
  - **Quantum-Classical Hybrid Loop**: Algoritmos de optimización clásica externa (COBYLA, SPSA, Gradiente) que ajustan iterativamente los parámetros cuánticos clásicos basándose en la retroalimentación de la medición de valor esperado.

---

## 🌐 Propósito de Visibilidad y Destino Remoto (Recomendación Estratégica)

- **Nivel de Visibilidad Recomendado**: 🟢 Público
- **Plataforma Remota Recomendada**: `GitHub`
- **Plataforma de Despliegue CI/CD Sugerida**: GitHub Pages
- **Justificación de Recursos**: Ideal para divulgación científica de código abierto, vitrina educativa y ejecución en GitHub Pages con minutos ilimitados de Actions en repos públicos.

---

## 🕒 Versionado, Fechas e Historial del Proyecto

- **Versión Actual SemVer**: `v1.0.1` (Completado Local - Pendiente de subir a remoto)
- **Fecha de Inicio**: 2026-10-17
- **Última Actualización**: 2026-10-21
- **Versiones de Software / Stack**:
  - `HTML5 Semántico + CSS3 HSL Dark Mode + ES2024 Modules`
  - `SQLite 3.45+ / WASM / Cloudflare D1`
  - `OpenQASM 3.0 / Qiskit 1.x / Google Cirq 1.4+`

## 📜 Historial de Cambios

| Fecha | Versión | Hito / Detalle Histórico |
| :--- | :---: | :--- |
| **2026-10-17** | `v0.1.0` | Creación del plan arquitectónico para la Capa 4 de Cómputo Cuántico Híbrido, formulación del problema Pedagógico e interactivo (Simulaciones en vivo en JS/WASM) y diseño de UI con sistema HSL. |
| **2026-10-21** | `v1.0.0` | Implementación completa de la SPA interactiva (`index.html`, `style.css`, `app.js`): visualizador de Esfera de Bloch, bucle interactivo VQE/QAOA con optimizadores COBYLA y SPSA, simulador de mitigación de errores ZNE y REM, generador multiformato OpenQASM 3.0 / Qiskit / Cirq, y quiz de autoevaluación. Completado Local sin git remoto. |
| 2027-01-01 | v1.0.1 | Cambio de marca Codex → Future Systems |

---

## 📋 Tareas Planificadas

- [x] **Fase 1: Análisis y Modelado Matemático**
  - [x] Redacción de la formulación matricial en notación Dirac en `README.md`.
  - [x] Implementación de aritmética de números complejos y matrices unitarias en `app.js`.
- [x] **Fase 2: Motor del Problema y Pre-Simulador Local**
  - [x] Codificación de modelos de energía para molécula de H2, cadena de Ising y corte máximo QAOA.
  - [x] Soporte para simulación interactiva paso a paso sin bloqueo de interfaz de usuario.
- [x] **Fase 3: Transpilación OpenQASM 3.0 y Conexión Híbrida**
  - [x] Generación de OpenQASM 3.0 y scripts Qiskit Python / Google Cirq en `app.js`.
  - [x] Integración de conceptos FinOps de capa gratuita IBM Quantum / Cirq.
- [x] **Fase 4: Persistencia y UI HSL**
  - [x] Interfaz gráfica Cyber-Quantum completa en `index.html` y diseño visual HSL con glassmorphism en `style.css`.
  - [x] Módulo interactivo de Extrapolación a Ruido Cero (ZNE) y matriz de confusión (REM).
  - [x] Quiz interactivo de autoevaluación cuántica con feedback dinámico.
  - [x] Verificación de responsividad, accesibilidad y semántica HTML5 (un único `<h1>`).
