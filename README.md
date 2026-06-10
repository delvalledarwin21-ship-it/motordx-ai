# ⚡ MotorDx AI — Diagnóstico Inteligente de Motores Eléctricos

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Powered by Gemini](https://img.shields.io/badge/Powered%20by-Gemini%20AI-blue)
![HTML](https://img.shields.io/badge/HTML-5-orange)

Herramienta de ingeniería que usa **Google Gemini AI** para diagnosticar fallas en motores eléctricos industriales a partir de parámetros técnicos y síntomas observados.

## 🎯 Problema que Resuelve

En la industria, el diagnóstico de fallas en motores eléctricos suele requerir técnicos especializados y tiempo considerable. Esta herramienta permite a ingenieros y técnicos obtener un **análisis experto inmediato** con:

- Identificación de fallas probables (con nivel de probabilidad)
- Análisis eléctrico/mecánico correlacionado
- Plan de mantenimiento correctivo paso a paso
- Indicadores de éxito medibles para verificar la reparación

## 🚀 Demo en Vivo

👉 [Ver en GitHub Pages](https://tu-usuario.github.io/motordx-ai/)

## ✨ Características

| Función | Descripción |
|---|---|
| 7 tipos de motor | Inducción trifásico/monofásico, síncrono, DC, paso a paso, servomotor |
| 15 síntomas | Selección por chips interactivos |
| Parámetros técnicos | Potencia, voltaje, corriente, RPM, temperatura, horas de operación |
| Diagnóstico IA | Gemini 2.0 Flash analiza el caso como ingeniero experto |
| Niveles de severidad | ALTA / MEDIA / BAJA con indicador visual |
| Sin backend | 100% client-side, la API Key nunca sale de tu navegador |

## 📋 Estructura del Diagnóstico

La IA genera un reporte con:
1. **Nivel de severidad** — riesgo operativo
2. **Fallas probables** — ordenadas por probabilidad
3. **Análisis eléctrico/mecánico** — parámetros esperados
4. **Acciones inmediatas** — para evitar daño mayor
5. **Plan de mantenimiento correctivo** — procedimiento paso a paso
6. **Prevención** — evitar recurrencia
7. **Indicadores de éxito** — cómo verificar la reparación

## 🛠️ Uso

### Opción 1: GitHub Pages (recomendado)
1. Haz fork de este repositorio
2. Ve a **Settings → Pages → Source: main branch / root**
3. Abre la URL generada
4. Ingresa tu Gemini API Key y úsala

### Opción 2: Local
```bash
git clone https://github.com/tu-usuario/motordx-ai.git
cd motordx-ai
# Abre index.html en tu navegador (no requiere servidor)
open index.html
```

## 🔑 Obtener API Key de Gemini

1. Ve a [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Crea una API Key gratuita
3. Pégala en el campo de la aplicación

> **Privacidad:** La API Key se usa directamente desde tu navegador. No se almacena en servidores ni se registra en ningún lugar.

## 🏗️ Tecnologías

- **HTML5 / CSS3 / JavaScript ES6+** — sin dependencias externas
- **Google Gemini 2.0 Flash API** — modelo de IA generativa
- **Fuentes:** Space Grotesk + JetBrains Mono (Google Fonts)

## 📐 Aplicación de Ingeniería

Este proyecto aplica conocimientos de:
- Máquinas eléctricas (motores de inducción, síncronos, DC)
- Análisis de fallas (FMEA)
- Mantenimiento predictivo y correctivo
- Parámetros eléctricos: corriente, voltaje, resistencia de aislamiento

## 🤝 Contribuir

1. Fork del repo
2. Crea una rama: `git checkout -b feature/nueva-funcion`
3. Commit: `git commit -m 'Agrega nueva función'`
4. Push: `git push origin feature/nueva-funcion`
5. Abre un Pull Request

## 📄 Licencia

MIT License — libre para uso académico y comercial. Ver [LICENSE](LICENSE).

---

Desarrollado en el contexto del programa de **Ingeniería Mecánica Eléctrica** · UJAT
