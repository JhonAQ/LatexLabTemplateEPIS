# 📚 Guía de Uso de la Plantilla EPIS

## 🎯 Inicio Rápido

### Paso 1: Configurar tu laboratorio

Edita `config/lab-info.tex` con la información de tu práctica:

```latex
\newcommand{\asignatura}{Tu Asignatura}
\newcommand{\titulopractica}{Título de la Práctica}
\newcommand{\nropractica}{01}
```

### Paso 2: Agregar logos

Coloca en `assets/images/`:

- `logo-epis.png`
- `logo-abet.png`

### Paso 3: Escribir contenido

Edita `sections/solucion-resultados.tex` con tus ejercicios y soluciones.

### Paso 4: Compilar

```bash
pdflatex main.tex
```

## 📝 Escribiendo Contenido

### Ejercicios Resueltos

```latex
\subsubsection*{Ejercicio 1}
\textbf{Enunciado:} Tu enunciado aquí

\textbf{Solución:} Tu solución aquí
```

### Código Fuente

```latex
\begin{lstlisting}[language=Python, caption=Mi código]
def hola():
    print("Hola EPIS")
\end{lstlisting}
```

### Imágenes

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\textwidth]{ruta/imagen.png}
    \caption{Descripción de la imagen}
\end{figure}
```

## 🎨 Personalización Avanzada

Ver el archivo `examples/ejemplo-lab-completo.tex` para un ejemplo completo.

## ❓ Problemas Comunes

**Error: "File not found: logo-epis.png"**

- Solución: Agrega los logos en `assets/images/`

**Error: "Undefined control sequence"**

- Solución: Verifica que todos los paquetes estén instalados

**Las tablas se ven mal**

- Solución: Ajusta los anchos en `sections/portada.tex`
