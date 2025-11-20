# 📝 Plantilla LaTeX para Laboratorios EPIS

Plantilla oficial de LaTeX para la presentación de laboratorios de la **Escuela Profesional de Ingeniería de Sistemas (EPIS)** de la Universidad Nacional de San Agustín de Arequipa.

## 📋 Descripción

Esta plantilla replica el formato oficial utilizado en Google Docs, adaptado completamente a LaTeX para facilitar la escritura de informes de laboratorio con un formato profesional y estandarizado.

## 🗂️ Estructura del Proyecto

```
LatexLabTemplateEPIS/
├── main.tex                    # Archivo principal del documento
├── config/                     # Configuración del documento
│   ├── packages.tex           # Paquetes necesarios
│   ├── settings.tex           # Configuraciones generales
│   ├── commands.tex           # Comandos personalizados
│   ├── header.tex             # Configuración del encabezado
│   └── lab-info.tex           # Información del laboratorio (EDITAR AQUÍ)
├── sections/                   # Secciones del documento
│   ├── portada.tex            # Información básica
│   ├── solucion-resultados.tex # Solución y resultados
│   ├── retroalimentacion.tex  # Retroalimentación general
│   └── referencias.tex        # Referencias bibliográficas
├── assets/
│   └── images/                # Imágenes (logos EPIS y ABET)
│       ├── logo-epis.png      # Logo de EPIS (agregar)
│       └── logo-abet.png      # Logo de ABET (agregar)
├── examples/                   # Ejemplos de laboratorios completos
└── README.md                   # Este archivo
```

## 🚀 Uso Rápido

### 1. **Editar la información del laboratorio**

Abre el archivo `config/lab-info.tex` y modifica los datos de tu práctica:

```latex
\newcommand{\asignatura}{Tu Asignatura}
\newcommand{\titulopractica}{Título de tu Práctica}
\newcommand{\nropractica}{01}
\newcommand{\aniolectivo}{2024-2025}
\newcommand{\semestre}{VI}
\newcommand{\fechapresentacion}{20 de Noviembre de 2025}
\newcommand{\horapresentacion}{23:59}
```

### 2. **Agregar integrantes y docentes**

En el mismo archivo `config/lab-info.tex`:

```latex
\newcommand{\integrantes}{%
    \begin{itemize}[leftmargin=*,topsep=0pt]
        \item Tu Nombre Completo
        \item Otro Integrante
    \end{itemize}
}

\newcommand{\docentes}{%
    \begin{itemize}[leftmargin=*,topsep=0pt]
        \item Nombre del Docente
    \end{itemize}
}
```

### 3. **Escribir el contenido**

Edita los archivos en `sections/`:

- **`solucion-resultados.tex`**: Ejercicios resueltos, propuestos, cuestionario y conclusiones
- **`referencias.tex`**: Bibliografía utilizada

### 4. **Agregar los logos**

Coloca las imágenes de los logos en `assets/images/`:

- `logo-epis.png` - Logo de la Escuela Profesional
- `logo-abet.png` - Logo de ABET

### 5. **Compilar el documento**

Compila `main.tex` con tu editor LaTeX favorito (TeXstudio, Overleaf, VS Code con LaTeX Workshop, etc.).

```bash
pdflatex main.tex
```

## 📦 Requisitos

- **LaTeX Distribution**: TeX Live, MiKTeX o MacTeX
- **Paquetes principales**:
  - babel (español)
  - fancyhdr (encabezados)
  - tcolorbox (cajas de sección)
  - listings o minted (código fuente)
  - graphicx (imágenes)

## 🎨 Características

✅ **Header automático** en todas las páginas con logos y datos de la universidad  
✅ **Secciones modulares** separadas en archivos individuales  
✅ **Cajas de sección** con títulos en rojo (color EPIS)  
✅ **Portada estructurada** con toda la información básica  
✅ **Soporte para código** con syntax highlighting  
✅ **Formato de tablas** profesional para organización de datos  
✅ **Espacio de retroalimentación** para el docente  
✅ **Sistema de referencias** bibliográficas

## 📝 Personalización

### Cambiar el color de los títulos

Edita en `config/settings.tex`:

```latex
\definecolor{epis-red}{RGB}{204,0,0}  % Ajusta RGB según necesites
```

### Agregar más ejercicios

En `sections/solucion-resultados.tex`, copia y pega las secciones de ejercicios:

```latex
\subsubsection*{Ejercicio 3}
\textbf{Enunciado:} ...
\textbf{Solución:} ...
```

### Modificar márgenes

En `config/packages.tex`:

```latex
\usepackage[a4paper,margin=2cm,top=3.5cm]{geometry}
```

## 🤝 Contribuir

Si deseas mejorar esta plantilla:

1. Haz un fork del repositorio
2. Crea una rama con tu mejora (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agregar mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

## 📄 Licencia

Esta plantilla es de uso libre para estudiantes de EPIS - UNSA.

## 👥 Autor

Creado para facilitar la elaboración de laboratorios en LaTeX para la comunidad EPIS.

---

**Universidad Nacional de San Agustín de Arequipa**  
**Escuela Profesional de Ingeniería de Sistemas**
