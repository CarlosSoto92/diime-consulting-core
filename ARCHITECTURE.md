# Arquitectura del Sistema: Diime Consulting Core (v1.0.0)

## 1. Intención de Diseño
Este repositorio alberga la instanciación técnica del Kernel Diime-Ops aplicada a la consultoría estratégica acelerada (Diime Consulting), presentada en CONIITEC 2026 con una compresión estimada de hasta 60% en ciclos de entrega (estimación por fases del cartel, no una medición controlada).

## 2. La Tríada Tecnológica Google
1. **Google NotebookLM:** Ingesta curada, aislamiento documental y grounding con respuestas limitadas a las fuentes cargadas y citadas.
2. **Google Gemini API & Python:** Razonamiento contextual multietapa, estructuración JSON y generación de diagnósticos ejecutivos.
3. **Google Antigravity:** Orquestación agéntica y despliegue rápido de interfaces y Productos Mínimos Viables (MVP).

## 3. Topología de Ramas
- `main`: Fuente Única de Verdad Consagrada (Inmutable, protegida).
- `demo`: Rama de staging e integración de MVPs.
- `feat/*`: Ramas de trabajo táctico de los agentes implementadores.
