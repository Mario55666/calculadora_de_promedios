Este es el contenido para tu archivo `README.md`, estructurado con una jerarquía clara, resaltado de funciones clave y una guía visual del funcionamiento del proyecto.

---

# 🧮 Calculadora de Promedio - IDC

*(Nota: El código fuente incluye un logotipo embebido en Base64 para una carga rápida y personalizada)*

## 📝 Descripción

La **Calculadora de Promedio IDC** es una herramienta web interactiva diseñada para ayudar a estudiantes y docentes a calcular promedios ponderados de forma dinámica. El sistema permite definir una cantidad variable de indicadores, asignarles pesos porcentuales y obtener un resultado visual inmediato sobre el estado académico (Aprobado, Recuperación o Desaprobado).

## ✨ Características Principales

* **Generación Dinámica:** Permite establecer el número exacto de indicadores a evaluar.
* **Validación de Pesos:** El sistema verifica que la suma de los porcentajes sea exactamente el **100%**.
* **Feedback Visual:**
* **Verde:** Aprobado (Promedio ≥ 13).
* **Naranja:** Recuperación (Promedio entre 10 y 12).
* **Rojo:** Desaprobado (Promedio < 10).


* **Tooltips Informativos:** Guía al usuario sobre cómo ingresar los datos correctamente.
* **Diseño Responsivo:** Optimizado para dispositivos móviles y escritorio.

---

## 🚀 Guía de Uso

### 1. Configuración Inicial

En el panel superior, ingresa el **número de indicadores** que deseas promediar y haz clic en el botón **"Generar Tabla"**.

### 2. Ingreso de Datos

Para cada fila generada, deberás completar:

* **Nota:** La calificación obtenida en ese indicador.
* **% Aporte:** El peso porcentual que tiene esa nota sobre el total.

### 3. Interpretación de Resultados

Al pie de la tabla, se mostrarán tres datos críticos:

1. **Suma de %:** Indica si has alcanzado el 100% de la carga académica.
2. **Promedio Final:** Calculado automáticamente mediante la fórmula:

$$\text{Promedio} = \sum_{i=1}^{n} (\text{Nota}_i \times \frac{\text{Porcentaje}_i}{100})$$


3. **Estado:** Un distintivo visual que indica tu situación académica actual.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del calculador.
* **CSS3:** Diseño moderno con variables de color, sombras suaves y transiciones.
* **JavaScript (Vanilla):** Lógica de cálculo, manipulación del DOM y validaciones en tiempo real.

---

## 📦 Instalación y Despliegue

No requiere dependencias externas. Para ejecutarlo:

1. Copia el código en un archivo llamado `index.html`.
2. Ábrelo en cualquier navegador moderno.

---

> **¿Te gustaría que añada una función para exportar estos resultados a un archivo PDF o mejorar la lógica de guardado local?**