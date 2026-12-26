<p align="center">
  <img src="assets/bootcamp-header.svg" alt="Bootcamp JavaScript ES2023" width="800">
</p>

<p align="center">
  <a href="https://github.com/ergrato-dev/bc-javascript-es2023/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-CC--BY--NC--SA--4.0-lightgrey.svg" alt="License CC BY-NC-SA 4.0"></a>
  <a href="#"><img src="https://img.shields.io/badge/semanas-28-yellow.svg" alt="28 Semanas"></a>
  <a href="#"><img src="https://img.shields.io/badge/horas-224-orange.svg" alt="224 Horas"></a>
  <a href="#"><img src="https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript" alt="JavaScript ES2023"></a>
</p>

<p align="center">
  <a href="README_EN.md"><img src="https://img.shields.io/badge/🇺🇸_English-0969DA?style=for-the-badge&logoColor=white" alt="English Version"></a>
</p>

---

## 📋 Descripción

Bootcamp intensivo de **28 semanas (7 meses)** enfocado en el dominio de JavaScript moderno (ES2023). Diseñado para llevar a estudiantes de cero a desarrollador JavaScript Junior, con énfasis en código limpio, mejores prácticas y proyectos del mundo real.

### 🎯 Objetivos

Al finalizar el bootcamp, los estudiantes serán capaces de:

- ✅ Dominar las características modernas de JavaScript (ES2023)
- ✅ Trabajar con programación asincrónica (Promises, async/await)
- ✅ Manipular el DOM y gestionar eventos de manera efectiva
- ✅ Consumir y trabajar con APIs REST usando Fetch API
- ✅ Aplicar programación funcional y patrones modernos
- ✅ Escribir tests automatizados con Vitest
- ✅ Implementar clean code y mejores prácticas
- ✅ Construir aplicaciones completas y complejas con JavaScript puro

### 🚀 ¿Por qué JavaScript Moderno?

> **JavaScript moderno desde el día 1** - Sin historia pre-ES2023, solo las mejores prácticas actuales.

Este bootcamp se enfoca exclusivamente en JavaScript ES2023 y características modernas. No perdemos tiempo en sintaxis antigua o patrones obsoletos. Los estudiantes aprenden directamente las herramientas y técnicas que usarán en el mundo profesional.

---

<!-- uso-ia:inicio -->
## 🤖 Uso de IA e integridad académica

> [!IMPORTANT]
> **Puedes usar IA, pero es obligatorio declararla y citarla.** Toda entrega incluye un archivo
> `USO-IA.md`, también si no usaste IA. Sin esa declaración, la entrega no se evalúa. Ocultar el uso de
> IA se trata como plagio.

- 📜 [Política de uso de IA](docs/uso-de-ia.md): qué se declara, cómo se cita y cómo afecta la evaluación.
- 📝 [Plantilla `USO-IA.md`](docs/plantillas/USO-IA.md): cópiala en cada entrega.

Este material se elaboró con asistencia de IA generativa. El historial de commits registra la participación de Claude (Anthropic). El autor del bootcamp responde por su contenido.
<!-- uso-ia:fin -->

---

## 🗓️ Estructura del Bootcamp

|          Etapa           | Semanas | Horas | Temas Principales                      |
| :----------------------: | :-----: | :---: | -------------------------------------- |
| **Fundamentos Modernos** |  1-12   |  96h  | ES2023, Módulos, Arrays/Objetos modernos |
|      **Intermedio**      |  13-24  |  96h  | Async, Fetch API, DOM, Storage         |
|       **Avanzado**       |  25-28  |  32h  | Testing, Patrones, Clean Code          |

**Total: 28 semanas** | **224 horas** de formación intensiva

> 📌 **Estado**: semanas 1-22 publicadas; semanas 23-28 en desarrollo. Detalle en el [índice del bootcamp](bootcamp/README.md).

---

## 📚 Contenido por Semana

Cada semana incluye:

```
bootcamp/week-xx-tema_principal/
├── README.md                 # Descripción y objetivos
├── rubrica-evaluacion.md     # Criterios de evaluación
├── checks.json               # Requisitos verificables del proyecto
├── 0-assets/                 # Diagramas SVG
├── 1-teoria/                 # Material teórico
├── 2-practicas/              # Labs guiados (lab-NN-tema)
├── 3-proyecto/               # Proyecto semanal
├── 4-recursos/               # Recursos adicionales
│   ├── ebooks-free/
│   ├── videografia/
│   └── webgrafia/
└── 5-glosario/               # Términos clave
```

### 🔑 Componentes Clave

- 📖 **Teoría**: Conceptos fundamentales con ejemplos del mundo real
- 💻 **Práctica**: Ejercicios progresivos y proyectos hands-on
- 📝 **Evaluación**: Evidencias de conocimiento, desempeño y producto
- 🎓 **Recursos**: Glosarios, referencias y material complementario

---

## 🛠️ Stack Tecnológico

| Tecnología | Uso |
| ---------- | --- |
| JavaScript ES2023 | Lenguaje principal, sin transpilar |
| Node.js LTS | Ejecutar labs y autograding |
| pnpm | Único gestor de paquetes (`pnpm dlx` en lugar de `npx`; nunca npm ni yarn) |
| Vitest | Testing y TDD (semanas 25-28) |
| Git | Control de versiones |

Versiones exactas en [docs/stack-versions.md](docs/stack-versions.md).

---

## 🚀 Inicio Rápido

### Prerrequisitos

- **Node.js** LTS y **pnpm** (versiones en [docs/stack-versions.md](docs/stack-versions.md))
- **jq** para el autograding (`./scripts/verificar-semana.sh --doctor` lo comprueba)
- **Git** para control de versiones
- **VS Code** (recomendado) con extensiones incluidas
- Navegador moderno (Chrome, Firefox, Edge)

### 1. Clonar el Repositorio

```bash
git clone https://github.com/ergrato-dev/bc-javascript-es2023.git
cd bc-javascript-es2023
```

### 2. Instalar Extensiones de VS Code

```bash
# Abrir en VS Code
code .

# Las extensiones recomendadas aparecerán automáticamente
# O ejecutar: Ctrl+Shift+P → "Extensions: Show Recommended Extensions"
```

### 3. Navegar a la Semana Actual

```bash
cd bootcamp/week-01-introduccion_javascript_moderno_es2023
```

### 4. Seguir las Instrucciones

Cada semana contiene un `README.md` con instrucciones detalladas. Antes de entregar el proyecto, compruébalo:

```bash
PROYECTO=ruta/a/tu/proyecto ./scripts/verificar-semana.sh 05
```

Detalle en [docs/autograding.md](docs/autograding.md).

---

## 📊 Metodología de Aprendizaje

### Estrategias Didácticas

- 🎯 **Aprendizaje Basado en Proyectos (ABP)**
- 🧩 **Práctica Deliberada**
- 🔄 **Coding Challenges**
- 👥 **Code Review entre pares**
- 🎮 **Live Coding**

### Distribución del Tiempo (8h/semana)

- **Teoría**: 2 horas
- **Prácticas**: 3.5 horas
- **Proyecto**: 2 horas
- **Recursos**: 0.5 horas

### Evaluación

Cada semana incluye tres tipos de evidencias:

1. **Conocimiento 🧠** (30%): Cuestionarios y evaluaciones teóricas
2. **Desempeño 💪** (40%): Ejercicios prácticos en clase
3. **Producto 📦** (30%): Entregables evaluables (proyectos funcionales)

**Criterio de aprobación**: Mínimo 70% en cada tipo de evidencia

---

## 📞 Soporte

- 💬 Discussions: [GitHub Discussions](https://github.com/ergrato-dev/bc-javascript-es2023/discussions)
- 🐛 Issues: [GitHub Issues](https://github.com/ergrato-dev/bc-javascript-es2023/issues)

---

## 📄 Licencia

Este proyecto está bajo la licencia [CC BY-NC-SA 4.0](LICENSE) (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 Internacional).

Puedes compartir y adaptar el material con fines educativos, siempre que des crédito, no lo uses comercialmente y distribuyas bajo la misma licencia.

---

## 🏆 Agradecimientos

- [MDN Web Docs](https://developer.mozilla.org/) - Por la mejor documentación de JavaScript
- [JavaScript.info](https://javascript.info/) - Por tutoriales excelentes
- [TC39](https://tc39.es/) - Por evolucionar JavaScript
- Comunidad JavaScript - Por los recursos y ejemplos

---

## 📚 Documentación Adicional

- [🤖 Instrucciones de Copilot](.github/copilot-instructions.md)
- [🔒 Política de Seguridad](SECURITY.md)

---

## ⚠️ Exención de Responsabilidad

> **AVISO LEGAL**: Este proyecto es material educativo de código abierto distribuido **"tal como está"** sin garantía de ningún tipo.

Al utilizar este repositorio y sus contenidos, aceptas las siguientes condiciones:

1. **Propósito educativo**: Este bootcamp es exclusivamente material de aprendizaje. No garantiza, explícita ni implícitamente, la obtención de empleo, certificación oficial o nivel de competencia específico al finalizarlo.

2. **Sin garantía de resultados**: Los resultados del aprendizaje dependen del esfuerzo, dedicación y circunstancias individuales de cada estudiante. Los autores y contribuidores no son responsables del progreso o resultados obtenidos.

3. **Exactitud del contenido**: Aunque se realiza un esfuerzo razonable para mantener el contenido actualizado y preciso, el ecosistema JavaScript evoluciona constantemente. Los autores no garantizan que todos los ejemplos, prácticas o referencias estén libres de errores o sean aplicables a versiones futuras.

4. **Recursos de terceros**: Los enlaces, libros, videos y herramientas externas referenciados pertenecen a sus respectivos propietarios. Los autores de este repositorio no se responsabilizan por la disponibilidad, exactitud o contenido de dichos recursos.

5. **Uso del código**: Los ejemplos de código se proporcionan con fines pedagógicos. Su uso en entornos de producción es responsabilidad exclusiva del usuario. Los autores no asumen responsabilidad por daños directos, indirectos o consecuentes derivados del uso de estos materiales.

6. **Propiedad intelectual**: El contenido original de este repositorio está bajo licencia [CC BY-NC-SA 4.0](LICENSE). Los estudiantes son responsables de respetar los derechos de autor de los recursos externos utilizados.

---

<p align="center">
  <strong>🎓 Bootcamp JavaScript Moderno (ES2023)</strong><br>
  <em>De cero a desarrollador JavaScript Junior en 7 meses</em>
</p>

<p align="center">
  <a href="bootcamp/week-01-introduccion_javascript_moderno_es2023">Comenzar Semana 1</a> •
  <a href="docs">Ver Documentación</a> •
  <a href="https://github.com/ergrato-dev/bc-javascript-es2023/issues">Reportar Issue</a>
</p>

<p align="center">
  Hecho con ❤️ para la comunidad de desarrolladores
</p>
