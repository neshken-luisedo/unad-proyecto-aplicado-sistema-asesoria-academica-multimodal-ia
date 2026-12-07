# Asesor Académico de Investigación con IA (v2.3.1) 🤖📚

¡Bienvenido al repositorio del **Asesor Académico de Investigación**! Este es un entorno de acompañamiento inteligente y multimodal diseñado para guiar a estudiantes de pregrado, posgrado y doctorado en la estructuración, redacción y validación de sus tesis o proyectos de grado, bajo los lineamientos institucionales de la UNAD.

El sistema opera de forma **100% local** en tu computador utilizando **Ollama** (con el modelo Llama 3.2) y la interfaz de terminal de **Claude Code**, garantizando la privacidad absoluta de tus datos y textos de investigación.

La versión **v2.3.1** fue evaluada mediante un piloto funcional de 35 casos de prueba. Los resultados, el registro de avance y la evaluación final se encuentran disponibles en la carpeta [`pruebas/`](./pruebas).

---

## 📋 Características Principales

- **Inicialización Inteligente (`/init`):** Analiza tu espacio de trabajo y genera la memoria del proyecto en un archivo `CLAUDE.md`.
- **Diagnóstico Multidimensional:** Evalúa tus borradores en tiempo real señalando aciertos (✅), mejoras (⚠️) y vacíos críticos (❌).
- **Sistema de Cohesión Obligatorio:** Integra una matriz de 7 conectores académicos obligatorios por párrafo para asegurar la fluidez del texto.
- **Ingeniería de Citación:** Domina y valida estilos internacionales (APA 7.ª ed., IEEE, Vancouver, Chicago) con verbos de reporte dinámicos.
- **Trazabilidad Completa:** Registra de forma íntegra cada diagnóstico en una bitácora automatizada (`REGISTRO_AVANCE.md`) para el seguimiento del tutor.
- **Fase de Evaluación Final:** Autoevalúa de forma orientativa el documento final contra la rúbrica oficial de proyecto de grado de la UNAD (100 puntos) y exporta un informe técnico.
- **Restricción de Autoría:** Corrige, orienta y fortalece tu propio trabajo; no redacta secciones completas desde cero.

---

## 🧪 Validación Funcional del Piloto (v2.3.1)

La versión v2.3.1 fue sometida a un piloto funcional con **35 casos de prueba** organizados en **7 módulos**: inicialización de sesión, estructura documental, estilo y redacción, citación y referencias, procesamiento de avances, actualización del registro de avance y fase final.

| Estado de cumplimiento | Casos | Porcentaje |
|---|---:|---:|
| Aprobado | 20 | 57,14 % |
| Aprobado (indirecto) | 6 | 17,14 % |
| Parcial | 1 | 2,86 % |
| No evidenciado | 5 | 14,29 % |
| No aplica | 3 | 8,57 % |
| **Total** | **35** | **100,00 %** |

En conjunto, **26 de los 35 casos (74,29 %)** cuentan con evidencia de conformidad funcional. La fase final aplicó la rúbrica institucional sobre un documento real y emitió un puntaje orientativo de **63/100**, sin sustituir la decisión del asesor o del comité académico.

> **Alcance de la validación:** el piloto comprobó el funcionamiento operativo del protocolo, no una mejora cuantificable en la calidad de la escritura académica. La cobertura se limitó a APA 7.ª edición; los estilos IEEE, Vancouver y Chicago, así como algunos escenarios de contingencia, quedaron pendientes para una iteración posterior.

Los detalles completos están en:

- [**Resultados y análisis del piloto v2.3.1**](./pruebas/piloto_v2.3.1/PruebasPiloto.docx)
- [**Evaluación final del proyecto de grado**](./pruebas/Evaluacion_Final_Proyecto_Grado.docx)
- [**Registro de avance utilizado durante el piloto**](./pruebas/REGISTRO_AVANCE.md)

---

## 🛠️ Requisitos del Sistema

- **Sistemas Operativos:** Windows 10 u 11 (64 bits).
- **Hardware Mínimo:** 8 GB de memoria RAM (se recomiendan 16 GB) y 10 GB de espacio libre en disco.
- **Software Base:** Node.js (versión 18 o superior).

---

## 🚀 Instalación y Configuración Rápida

Sigue estos pasos en PowerShell para desplegar el entorno por primera vez:

### 1. Instalar Ollama y descargar el modelo de IA
Descarga el instalador desde [ollama.com](https://ollama.com) o ejecútalo por terminal:
```powershell
winget install Ollama.Ollama
```
Una vez abierto Ollama en segundo plano, descarga el modelo oficial:
```powershell
ollama pull llama3.2
```

### 2. Instalar Claude Code
```powershell
npm install -g @anthropic-ai/claude-code
```

### 3. Conectar Claude Code con Ollama
Configura las variables de entorno para redirigir Claude Code al modelo local:
```powershell
$env:ANTHROPIC_BASE_URL = "http://localhost:11434"
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
```

> Estas variables solo permanecen activas en la ventana actual de PowerShell. Para conservarlas, créalas en un archivo `.env` dentro de la carpeta de tu proyecto. Consulta el [Manual de Usuario](./docs/Manual_Usuario.pdf) para más detalles.

### 4. Instalar el Skill del Asesor
Copia el archivo `SKILL.md` del protocolo (y, si los tienes, `WELCOME.md` y `REGISTRO_AVANCE.md`) dentro de la ruta de habilidades de tu usuario en Windows:
```text
C:\Users\TuUsuario\.claude\skills\asesor-academico-multimodal\
```
Reinicia Claude Code y verifica que el asesor quede activo.

---

## 📖 Modo de Uso

1. Abre PowerShell dentro de la carpeta donde tienes tu tesis o proyecto.
2. Inicia la interfaz local del asistente:
   ```powershell
   claude --model llama3.2
   ```
3. **Punto de partida (Primera Vez):** Escribe el comando de inicialización absoluta para mapear tu proyecto:
   ```text
   > /init
   ```
4. El asesor te solicitará los metadatos de tu investigación (Nivel, Modalidad, Estilo de citación, Título y Objetivos). Rellena los datos y el entorno se configurará automáticamente con un progreso inicial del `0 %`.
5. **Interactúa y comparte:** Envía tus borradores o ideas usando frases clave como *"revisa mi avance"*, *"corrige esta sección"* o *"ayuda con el marco teórico"*.
6. **Cierre del proceso:** Cuando el proyecto esté cerca del `100 %`, solicita la *"evaluación final del documento"* para aplicar la rúbrica UNAD y generar el informe correspondiente.

> ⚠️ **Nota importante:** El asesor funciona bajo una estricta política de **restricción ante la redacción desde cero**. Su función es corregir y robustecer tu propio trabajo escrito, no redactar textos completos por ti.

---

## 📁 Estructura del Repositorio

| Ruta | Contenido |
|---|---|
| [`docs/`](./docs) | Manuales de usuario y técnico del protocolo. |
| [`insumo/`](./insumo) | Registro de avance de ejemplo utilizado como insumo del piloto. |
| [`pruebas/`](./pruebas) | Evidencias del piloto funcional v2.3.1, evaluación final y registro de avance. |
| `README.md` | Presentación del proyecto, instalación y resultados principales. |

---

## 📚 Documentación Adjunta

Para obtener explicaciones detalladas y resolver dudas avanzadas, consulta la carpeta [`/docs`](./docs):

- [**Manual de Usuario (PDF, v2.2.0)**](./docs/Manual_Usuario.pdf): Guía práctica paso a paso para estudiantes, con ejemplos de interacción en consola y tablas de conectores.
- [**Manual Técnico (PDF, v2.2.0)**](./docs/Manual_Técnico.pdf): Arquitectura del protocolo, especificación de componentes, variables de entorno y solución de errores en la terminal.

> Los manuales documentan la versión v2.2.0. Las evidencias del piloto corresponden a la versión v2.3.1 y se incluyen en la carpeta [`pruebas/`](./pruebas).

---

## 📄 Licencia

Este proyecto está bajo el protocolo de código abierto y acompañamiento académico multimodal. Queda libre para su uso y adaptación por parte de la comunidad estudiantil e investigadores.
