# 💰 Simulador de Plazos Fijos

Una aplicación web de una sola página construida con React y Vite que ayuda a los usuarios a determinar la mejor opción de plazo fijo entre tres bancos argentinos: Banco Provincia, Banco Nación y Banco Hipotecario.

## 🎯 Características

- **Capital fijo**: $850,000 ARS
- **Análisis de 3 bancos**: Provincia, Nación e Hipotecario
- **3 modalidades de reinversión**: Anual, Trimestral y Mensual
- **Cálculo de interés compuesto** para modalidades trimestral y mensual
- **Validación de entrada** en tiempo real
- **Recomendación automática** de la mejor opción
- **Interfaz responsive** y amigable para móviles
- **Sin backend**: Todo el procesamiento es del lado del cliente

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js (versión 16 o superior)
- npm o yarn

### Instalación

1. Clone el repositorio o descargue los archivos

2. Instale las dependencias:
```bash
npm install
```

3. Inicie el servidor de desarrollo:
```bash
npm run dev
```

4. Abra su navegador en `http://localhost:5173`

### Build para Producción

```bash
npm run build
```

Los archivos optimizados se generarán en la carpeta `dist/`.

## 📋 Cómo Usar

1. **Ingrese las tasas**: Para cada banco, ingrese las tasas de interés anuales de los últimos 3 años
2. **Valide los datos**: Asegúrese de que todas las tasas estén entre 0 y 200
3. **Calcule**: Haga clic en el botón "Calcular"
4. **Vea los resultados**: 
   - Revise las tres modalidades para cada banco
   - Vea la recomendación destacada
   - Compare rendimientos y capitales finales

## 🧮 Fórmulas de Cálculo

### Tasa Promedio
```
Tasa Promedio = (Año 1 + Año 2 + Año 3) / 3
```

### Modalidad Anual
```
Capital Final = Capital × (1 + Tasa Promedio / 100)
```

### Modalidad Trimestral
```
Tasa Trimestral = Tasa Promedio / 4 / 100
Capital Final = Capital × (1 + Tasa Trimestral)^4
```

### Modalidad Mensual
```
Tasa Mensual = Tasa Promedio / 12 / 100
Capital Final = Capital × (1 + Tasa Mensual)^12
```

## 📁 Estructura del Proyecto

```
simulador-plazos-fijos/
├── src/
│   ├── App.jsx              # Componente principal
│   ├── Calculator.js        # Funciones puras de cálculo
│   ├── InputForm.jsx        # Formulario con validación
│   ├── Results.jsx          # Visualización de resultados
│   ├── main.jsx            # Punto de entrada
│   └── index.css           # Estilos globales
├── index.html              # Plantilla HTML
├── package.json            # Dependencias y scripts
└── vite.config.js         # Configuración de Vite
```

## 🛠️ Tecnologías

- **React 18** - Librería de UI
- **Vite** - Build tool y dev server
- **CSS puro** - Estilos personalizados
- **JavaScript ES6+** - Lógica de la aplicación

## 🎨 Colores por Banco

- **Banco Provincia**: Azul (#1e40af)
- **Banco Nación**: Verde (#059669)
- **Banco Hipotecario**: Rojo (#dc2626)

## 📱 Responsive Design

La aplicación está optimizada para:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (hasta 767px)

## 🔒 Validaciones

- Todos los campos son obligatorios
- Las tasas deben ser números válidos
- Rango permitido: 0% - 200%
- El botón "Calcular" se habilita solo cuando todos los campos son válidos

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abra un issue primero para discutir los cambios que le gustaría hacer.

---

Desarrollado con ❤️ para ayudar en decisiones financieras inteligentes
