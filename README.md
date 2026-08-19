# 🇨🇴 Colombia Responde

## 🤖 Agente de IA para emergencias y solidaridad en Colombia

**Colombia Responde** es un agente de inteligencia artificial diseñado para orientar a personas afectadas por una emergencia sísmica y conectar a quienes desean ayudar con canales y fuentes oficiales.

### 🌐 Demo

👉 https://colombia-responde.ai.studio

---

## 🎯 Objetivo

Facilitar el acceso a información confiable durante una emergencia y ayudar a las personas a encontrar rápidamente el recurso oficial que necesitan.

El agente está pensado para dos tipos de usuarios:

- 🚨 Personas afectadas que necesitan ayuda.
- 🤝 Personas que quieren ayudar.

---

## 🆘 ¿Qué puede hacer?

### Para personas afectadas

- 🚨 Orientación ante emergencias.
- 🏠 Información sobre vivienda y afectaciones.
- 🎒 Orientación ante pérdida de pertenencias.
- 📄 Orientación sobre documentos perdidos.
- 🔎 Orientación para búsqueda de personas desaparecidas.
- 📍 Acceso a información oficial.

### Para quienes quieren ayudar

- 💰 Orientación sobre donaciones.
- 📦 Información sobre ayudas materiales.
- 🤝 Orientación sobre voluntariado.
- 📢 Acceso a información oficial para compartir.

---

## 🔐 Seguridad

El agente está diseñado para:

- Priorizar situaciones de peligro inmediato.
- Dirigir emergencias al **123**.
- No inventar información crítica.
- No inventar cuentas de donación.
- No confirmar información sobre personas desaparecidas sin fuentes oficiales.
- Evitar solicitar datos personales innecesarios.
- Advertir sobre posibles estafas.
- Priorizar fuentes institucionales.

> El agente no sustituye a los servicios de emergencia, organismos de socorro, profesionales médicos ni autoridades.

---

## 📚 Fuentes oficiales

El proyecto prioriza fuentes institucionales como:

- [UNGRD](https://www.gestiondelriesgo.gov.co/)
- [Servicio Geológico Colombiano](https://www.sgc.gov.co/sismos)
- [Medicina Legal — SIRDEC](https://siclico.medicinalegal.gov.co/consultasPublicas/Desaparecidos.xhtml)
- [Defensa Civil Colombiana](https://www.defensacivil.gov.co/)
- [Policía Nacional](https://www.policia.gov.co/)
- [Cruz Roja Colombiana](https://www.cruzrojacolombiana.org/)

---

## 🧠 Tecnologías

- Google AI Studio
- Gemini
- React
- TypeScript
- HTML/CSS
- IA generativa
- Integración mediante API
- Arquitectura frontend/backend

---

## 🏗️ Arquitectura

```text
                    USUARIO
                       │
                       ▼
              COLOMBIA RESPONDE
                       │
                       ▼
                  AGENTE IA
                       │
              ┌────────┴────────┐
              ▼                 ▼
           GEMINI        FUENTES OFICIALES
              │                 │
              └────────┬────────┘
                       ▼
              RESPUESTA SEGURA
                       │
                       ▼
                    USUARIO
