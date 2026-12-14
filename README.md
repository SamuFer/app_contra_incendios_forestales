# 🔥 IgnisGuard - Monitoreo e Inteligencia Contra Incendios Forestales

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=Leaflet&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

Plataforma web interactiva diseñada para el monitoreo, prevención y predicción de incendios forestales en entornos rurales o a nivel general de España. Integra visualización histórica mediante mapas de calor, simulación de telemetría IoT de drones patrulla en tiempo real y análisis preventivo basado en variables meteorológicas (Regla de los 30). **Desarrollado en la hackathon --> 1ra version Cubethon 2026 --> de la platarforma de alojamiento web CUBEPATH**.

🔗 **Demo en vivo:** [Ver aplicación en Vercel](https://app-contra-incendios-forestales.vercel.app/)

---

## 🚀 Características Principales

* **🗺️ Visor de Mapa de Calor Interactivo:** Generado con Leaflet.js y OpenStreetMap para identificar puntos de calor y nivel de riesgo por Comunidades Autónomas o provincias o pueblos.
* **📊 Análisis Histórico Comparativo:** Selección de datos por año o meses (por ejemplo: 2024, 2025, 2026) para detectar recurrencias de incendios y planificar campañas preventivas.
* **🛰️ Patrullaje con Drones (Simulación IoT):** Monitorización de telemetría en tiempo real con datos de temperatura térmica, batería, coordenadas GPS y detección temprana en puntos críticos.
* **🤖 Algoritmo de Predicción IA:** Evaluación automatizada basada en condiciones meteorológicas (regla de los 30) para alertar sobre riesgos de ignición lo mas antes posible.
* **📞 Marcación Rápida de Emergencia:** Acceso directo e integrado con servicios de respuesta rápida (por ejemplo: 112).

---

## 🛠️ Stack Tecnológico

* **Frontend:** Astro (Framework ultra ligero orientado a rendimiento)
* **Estilos:** Tailwind CSS
* **Mapas:** Leaflet.js + OpenStreetMap
* **Despliegue:** Vercel (CI/CD automático desde GitHub)
* ***Soporte previo contenerizado:** Docker + Nginx (Multi-stage build)*

---

## 💻 Desarrollo Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/SamuFer/app_contra_incendios_forestales

# 2. Entrar al directorio
cd app_contra_incendios_forestales

# 3. Instalar dependencias
npm install

# 4. Iniciar servidor de desarrollo
npm run dev
```
