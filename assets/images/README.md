# 🖼️ Imágenes de la Plantilla

## Logos Requeridos

Esta carpeta debe contener los siguientes logos para que la plantilla funcione correctamente:

### 1. `logo-epis.png`

- **Descripción**: Logo oficial de la Escuela Profesional de Ingeniería de Sistemas
- **Tamaño recomendado**: 300x300 px o superior
- **Formato**: PNG con fondo transparente
- **Ubicación en el documento**: Header izquierdo

### 2. `logo-abet.png`

- **Descripción**: Logo de ABET (Accreditation Board for Engineering and Technology)
- **Tamaño recomendado**: 300x300 px o superior
- **Formato**: PNG con fondo transparente
- **Ubicación en el documento**: Header derecho

## 📥 Cómo Obtener los Logos

1. **Logo EPIS**: Puedes solicitarlo en la oficina de la escuela o descargarlo del sitio web oficial de EPIS-UNSA
2. **Logo ABET**: Disponible en el sitio web oficial de ABET (https://www.abet.org/)

## 📐 Recomendaciones

- Usa imágenes de **alta resolución** para una mejor calidad de impresión
- Prefiere **formato PNG** con fondo transparente
- Si los logos son muy grandes, LaTeX los ajustará automáticamente
- Mantén la **proporción de aspecto** original de los logos

## ⚙️ Ajustar el Tamaño de los Logos

Si necesitas cambiar el tamaño de los logos, edita el archivo `config/header.tex`:

```latex
\includegraphics[height=1.5cm]{assets/images/logo-epis.png}  % Cambia 1.5cm
\includegraphics[height=1.5cm]{assets/images/logo-abet.png}  % Cambia 1.5cm
```

---

**Nota**: La plantilla NO compilará correctamente si faltan estos logos. Asegúrate de agregarlos antes de compilar.
