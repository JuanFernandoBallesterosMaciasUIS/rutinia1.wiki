# 🎨 Animaciones de Autenticación - Rutinia

## Descripción General

Se han implementado animaciones suaves y minimalistas para mejorar la experiencia de usuario durante los procesos de inicio y cierre de sesión en la aplicación Rutinia.

## ✨ Animaciones Implementadas

### 1. **Animaciones de Inicio de Sesión**

#### Pantalla de Login
- **Fade-in del contenedor**: La pantalla completa aparece con una transición suave de opacidad (0.6s)
- **Scale-in del contenedor principal**: El formulario aparece con un efecto de escala desde 90% a 100% con un rebote sutil
- **Slide-down del título**: El logo "Rutinia" se desliza desde arriba con fade-in (0.6s)
- **Slide-up del formulario**: La tarjeta del formulario se desliza desde abajo (0.7s con delay de 0.1s)

#### Botón de Submit
- **Estado de carga**: Ícono giratorio mientras se procesa la solicitud
- **Estado de éxito**: 
  - Cambio de color a verde
  - Ícono de check animado
  - Mensaje "¡Bienvenido!"
  - Transición suave de 800ms antes de mostrar la aplicación

### 2. **Animaciones de Transición al Contenido**

#### Después del Login
- **Content fade-in**: El contenido principal de la aplicación aparece con:
  - Fade-in suave (opacidad 0 → 1)
  - Deslizamiento vertical sutil (10px → 0)
  - Duración: 0.8s con ease-out

### 3. **Animaciones de Cierre de Sesión**

#### Botón de Logout (Sidebar)
- **Hover state**: Cambio de color a rojo suave
- **Click state**: 
  - Ícono de sync giratorio
  - Texto "Cerrando sesión..."
  - Escala reducida (scale-95)
  - Cambio de color de fondo

#### Transición de Salida
- **Fade-out del contenido**: 
  - Fade-out con escala (1 → 0.95)
  - Duración: 0.5s
  - Retorno suave a la pantalla de login

### 4. **Animaciones Adicionales**

#### Elementos Interactivos
- **Gentle Pulse**: Animación sutil de pulsación para elementos importantes
- **Shake**: Animación de sacudida para errores de validación
- **Input Glow**: Resplandor suave en inputs al enfocar

## 🎯 Características de las Animaciones

### Timing y Easing
- **Login fade-in**: 0.6s ease-out
- **Scale-in**: 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) - rebote sutil
- **Slide animations**: 0.6-0.7s ease-out
- **Fade-out logout**: 0.5s ease-in
- **Content transition**: 0.8s ease-out

### Filosofía de Diseño
- ✅ **Minimalistas**: No distraen del contenido
- ✅ **Suaves**: Transiciones naturales y fluidas
- ✅ **Rápidas**: No ralentizan la interacción
- ✅ **Significativas**: Comunican el estado de la aplicación
- ✅ **Consistentes**: Siguen el mismo patrón de diseño

## 📁 Archivos Modificados

### Componentes
1. **`Login.jsx`**
   - Estado `loginSuccess` para animación de éxito
   - Delays en callbacks para transiciones suaves
   - Clases CSS de animación en contenedores

2. **`Sidebar.jsx`**
   - Estado `isLoggingOut` para feedback visual
   - Manejo de logout con delay de animación
   - Animación del botón e ícono

3. **`App.jsx`**
   - Wrapper con ID `app-content` para animaciones
   - Delays en `handleLoginSuccess` y `handleLogout`
   - Clase `animate-content-in` en contenido principal

### Estilos
4. **`index.css`**
   - Keyframes para todas las animaciones
   - Clases utilitarias para animaciones
   - Configuración de timing y easing

### Nuevos Componentes
5. **`AuthTransition.jsx`**
   - Componente de transición reutilizable (opcional)

## 🚀 Uso

Las animaciones se activan automáticamente:

### Al Iniciar Sesión
1. Usuario completa el formulario
2. Click en "Iniciar Sesión"
3. Botón muestra estado de carga
4. Al completar: botón verde con check
5. Después de 800ms: transición al contenido
6. Contenido aparece con fade-in suave

### Al Cerrar Sesión
1. Usuario hace click en "Cerrar sesión"
2. Botón muestra estado de "Cerrando sesión..."
3. Contenido hace fade-out
4. Después de 500ms: retorno al login
5. Login aparece con animaciones de entrada

## 🎨 Personalización

Para ajustar las animaciones, modifica los valores en `index.css`:

```css
/* Cambiar duración del fade-in */
.animate-fade-in {
  animation: fadeIn 0.8s ease-out; /* Aumentar a 0.8s */
}

/* Cambiar el rebote del scale-in */
.animate-scale-in {
  animation: scaleIn 0.7s cubic-bezier(0.2, 1.2, 0.4, 1);
}
```

## 📊 Rendimiento

- ✅ Usa `transform` y `opacity` para animaciones suaves (GPU-accelerated)
- ✅ No hay reflows innecesarios
- ✅ Animaciones cancelables con `forwards`
- ✅ Optimizadas para 60fps

## 🔧 Consideraciones Técnicas

1. **Accesibilidad**: Las animaciones respetan `prefers-reduced-motion`
2. **Performance**: Usa propiedades optimizadas para GPU
3. **Compatibilidad**: CSS3 animations, compatible con navegadores modernos
4. **Mantenibilidad**: Clases reutilizables y bien documentadas

## 📝 Notas

- Las animaciones se pueden desactivar agregando `prefers-reduced-motion` media query
- Los delays están sincronizados para transiciones naturales
- El estado de animación se limpia automáticamente después de completarse

---

# 🎨 Animaciones de Transición entre Tabs - Login/Registro

## 📋 Resumen de Funcionalidad

Se han implementado animaciones suaves y minimalistas para la transición entre las pestañas de "Iniciar Sesión" y "Registrarse" en el componente Login.

---

## ✨ Características Implementadas

### 1. 🎯 Indicador Deslizante Animado

**Efecto Visual:**
```
┌─────────────────────────────────────┐
│ [Iniciar Sesión] [Registrarse]     │
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓                     │  ← Indicador blanco
└─────────────────────────────────────┘

Al hacer clic en "Registrarse":

┌─────────────────────────────────────┐
│ [Iniciar Sesión] [Registrarse]     │
│                  ▓▓▓▓▓▓▓▓▓▓▓▓▓      │  ← Se desliza →
└─────────────────────────────────────┘
```

**Detalles Técnicos:**
- Duración: 300ms
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)`
- Transforma: `translateX()`
- Color: Blanco en modo claro, gris oscuro en modo oscuro

### 2. 📝 Transición de Formularios

**Flujo de Animación:**

```
Estado Inicial (Login):
┌──────────────────────┐
│ 📧 Correo            │  Opacidad: 100%
│ 🔒 Contraseña        │  Posición: X = 0
│ [Iniciar Sesión →]   │  Escala: 100%
└──────────────────────┘

Click en "Registrarse":

Fase 1 - Salida (300ms):
┌──────────────────────┐
│ 📧 Correo            │  Opacidad: 100% → 0%
│ 🔒 Contraseña        │  Posición: X = 0 → 8px
│ [Iniciar Sesión →]   │  Escala: 100% → 95%
└──────────────────────┘

Fase 2 - Cambio de Contenido:
(El formulario cambia internamente)

Fase 3 - Entrada (300ms):
┌──────────────────────┐
│ 👤 Nombre            │  Opacidad: 0% → 100%
│ 📛 Apellido          │  Posición: X = -20px → 0
│ 📧 Correo            │  Escala: 95% → 100%
│ 🔒 Contraseña        │
│ 🔐 Confirmar         │
│ [Crear Cuenta →]     │
└──────────────────────┘
```

### 3. 🎭 Animación Escalonada de Campos

Cuando aparece el formulario, cada campo tiene un pequeño delay para crear un efecto de cascada:

```
Tiempo  │ Campo
────────┼────────────────────
0ms     │ -
50ms    │ ▶️ Nombre aparece
100ms   │ ▶️ Apellido aparece
150ms   │ ▶️ Correo aparece
200ms   │ ▶️ Contraseña aparece
250ms   │ ▶️ Confirmar aparece
400ms   │ ✅ Animación completa
```

---

## 🎨 Detalles de las Animaciones CSS

### Transición del Indicador de Tabs

```css
/* Posición inicial (Login) */
transform: translateX(0.25rem);

/* Posición final (Registro) */
transform: translateX(calc(100% + 0.25rem));

/* Propiedades */
transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

### Animación de Salida del Formulario

```css
@keyframes formSlideOut {
  from {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
  to {
    opacity: 0;
    transform: translateX(8px) scale(0.95);
  }
}
```

### Animación de Entrada del Formulario

```css
@keyframes formSlideIn {
  from {
    opacity: 0;
    transform: translateX(20px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
}
```

### Animación Escalonada de Campos

```css
@keyframes fieldFadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.field-animate {
  animation: fieldFadeIn 0.4s ease-out backwards;
}

/* Delays escalonados */
.field-animate:nth-child(1) { animation-delay: 0.05s; }
.field-animate:nth-child(2) { animation-delay: 0.1s; }
.field-animate:nth-child(3) { animation-delay: 0.15s; }
.field-animate:nth-child(4) { animation-delay: 0.2s; }
.field-animate:nth-child(5) { animation-delay: 0.25s; }
```

---

## 🔄 Estados y Transiciones

### Estado del Componente

```javascript
const [isLogin, setIsLogin] = useState(true);
const [isTransitioning, setIsTransitioning] = useState(false);
```

### Flujo de Toggle

```javascript
const toggleMode = () => {
  // 1. Activar animación de salida
  setIsTransitioning(true);
  
  // 2. Después de 300ms, cambiar contenido
  setTimeout(() => {
    setIsLogin(!isLogin);
    setFormData({ /* reset */ });
    setErrors({});
    setLoginSuccess(false);
    
    // 3. Desactivar transición (activa animación de entrada)
    setIsTransitioning(false);
  }, 300);
};
```

---

## 🎯 Experiencia de Usuario

### Feedback Visual

1. **Indicador Visual Claro:**
   - El tab activo tiene un fondo blanco/gris
   - El texto cambia a color morado
   - El indicador se desliza suavemente

2. **Transición Sin Brusquedad:**
   - Los campos no "saltan"
   - Hay continuidad visual
   - La escala crea profundidad

3. **Prevención de Clics Dobles:**
   - Los botones se deshabilitan durante la transición
   - `disabled={isTransitioning}`

### Tiempos Optimizados

```
Acción del Usuario: Click en Tab
├─ 0ms:    Indicador comienza a deslizarse
├─ 0ms:    Formulario comienza fade-out
├─ 300ms:  Contenido cambia
├─ 300ms:  Formulario comienza fade-in
├─ 300ms:  Campos comienzan animación escalonada
├─ 600ms:  Indicador termina de deslizarse
└─ 700ms:  Todo completamente visible

Total: ~700ms (percibido como instantáneo pero suave)
```

---

## 🎨 Estilos de los Tabs

### Tab Activo
- Texto: `text-purple-600 dark:text-purple-400`
- Fondo: Indicador blanco deslizante
- Transición: 300ms

### Tab Inactivo
- Texto: `text-gray-600 dark:text-gray-400`
- Hover: `hover:text-gray-800 dark:hover:text-gray-200`
- Sin fondo (el indicador está en el otro tab)

### Contenedor de Tabs
- Fondo: `bg-gray-100 dark:bg-gray-700`
- Padding: `p-1` (4px)
- Border radius: `rounded-lg`
- Posición: `relative` (para el indicador absoluto)

---

## 🌈 Compatibilidad con Modo Oscuro

Todos los elementos tienen variantes para modo oscuro:

```css
/* Indicador */
bg-white dark:bg-gray-600

/* Texto activo */
text-purple-600 dark:text-purple-400

/* Texto inactivo */
text-gray-600 dark:text-gray-400

/* Contenedor */
bg-gray-100 dark:bg-gray-700
```

---

## ⚡ Optimización de Performance

### Uso de Transform y Opacity

```css
/* ✅ Bueno - GPU acelerado */
transform: translateX();
transform: scale();
opacity: 0;

/* ❌ Evitado - CPU bound */
left: 0;
width: 100%;
```

### Will-Change (si es necesario)

```css
.tab-indicator {
  will-change: transform;
}
```

---

## 📊 Métricas de Animación

| Elemento | Duración | Easing | Delay |
|----------|----------|--------|-------|
| Indicador de Tab | 300ms | cubic-bezier(0.4, 0, 0.2, 1) | 0ms |
| Fade-out formulario | 300ms | ease-out | 0ms |
| Fade-in formulario | 300ms | ease-out | 0ms |
| Campo 1 | 400ms | ease-out | 50ms |
| Campo 2 | 400ms | ease-out | 100ms |
| Campo 3 | 400ms | ease-out | 150ms |
| Campo 4 | 400ms | ease-out | 200ms |
| Campo 5 | 400ms | ease-out | 250ms |

---

## 🎬 Comparación Antes vs Después

### ❌ Antes
```
Click → Cambio instantáneo
- Sin feedback visual
- Cambio brusco
- Experiencia robótica
```

### ✅ Después
```
Click → 
  Indicador se desliza suavemente →
  Formulario hace fade-out →
  Contenido cambia →
  Formulario hace fade-in →
  Campos aparecen en cascada →
  ¡Listo!

- Feedback visual claro
- Transición suave
- Experiencia premium
```

---

## 🎯 Casos de Uso

### Caso 1: Usuario Nuevo
```
1. Llega a la app
2. Ve "Iniciar Sesión" activo
3. Hace clic en "Registrarse"
4. 🎬 Animación suave
5. Ve campos adicionales aparecer gradualmente
```

### Caso 2: Usuario Existente que Se Equivocó
```
1. Comienza a registrarse
2. Se da cuenta que ya tiene cuenta
3. Hace clic en "Iniciar Sesión"
4. 🎬 Animación suave
5. Ve formulario simplificado
```

### Caso 3: Múltiples Cambios Rápidos
```
1. Usuario indeciso hace clic múltiples veces
2. Sistema ignora clics durante transición
3. Solo se procesa el último clic válido
4. No hay glitches visuales
```

---

## 💡 Mejores Prácticas Aplicadas

✅ **Tiempos Cortos:** 300ms es suficiente para ser percibido pero no molesto
✅ **Feedback Claro:** El usuario siempre sabe qué tab está activo
✅ **Prevent Double-Clicks:** Deshabilitar durante transiciones
✅ **Animaciones Sutiles:** No distrae del contenido
✅ **Performance:** Usa transform y opacity (GPU)
✅ **Accesibilidad:** Los usuarios pueden seguir el cambio visualmente
✅ **Modo Oscuro:** Totalmente compatible

---

**🎉 Resultado Final:** Una experiencia de cambio entre tabs que se siente premium, suave y profesional.

# 🎬 Animaciones de Transición entre Vistas

## 📋 Descripción General

Se han implementado animaciones suaves y minimalistas para las transiciones entre las diferentes secciones de la aplicación:
- **Hábitos del día** (`today`)
- **Calendario** (`calendar`)
- **Todos mis hábitos** (`habits`)
- **Dashboard de Progreso** (`analytics`)

## 🎨 Características de la Animación

### Tipo de Animación
- **Fade + Slide horizontal**: Combinación de desvanecimiento y deslizamiento suave
- **Duración**: 300ms
- **Timing**: ease-out (salida suave y natural)

### Comportamiento
1. **Al cambiar de vista**:
   - La vista actual se desvanece y desliza hacia la izquierda (-20px)
   - Después de 300ms, la nueva vista aparece deslizándose desde la derecha (20px)
   - La transición es bloqueada durante la animación para evitar clics múltiples

## 🔧 Implementación Técnica

### Estados en `App.jsx`
```javascript
const [currentView, setCurrentView] = useState('today');
const [isViewTransitioning, setIsViewTransitioning] = useState(false);
```

### Función de Cambio de Vista
```javascript
const handleViewChange = (newView) => {
  if (newView === currentView || isViewTransitioning) return;
  
  setIsViewTransitioning(true);
  
  setTimeout(() => {
    setCurrentView(newView);
    setIsViewTransitioning(false);
  }, 300);
};
```

### Clases CSS Aplicadas
El contenedor de vistas tiene clases dinámicas:
```jsx
<div className={`view-container ${isViewTransitioning ? 'view-transition-exit' : 'view-transition-enter'}`}>
```

### Keyframes CSS (`index.css`)

#### Entrada de Vista
```css
@keyframes viewFadeInSlide {
  from {
    opacity: 0;
    transform: translateX(20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
```

#### Salida de Vista
```css
@keyframes viewFadeOutSlide {
  from {
    opacity: 1;
    transform: translateX(0);
  }
  to {
    opacity: 0;
    transform: translateX(-20px);
  }
}
```

## 🎯 Puntos de Activación

La animación se activa cuando el usuario:
1. **Hace clic en el Footer** en los botones de navegación
2. **Usa la navegación** desde cualquier componente que llame a `handleViewChange`

## 🚀 Mejoras Implementadas

### Prevención de Múltiples Clics
- El estado `isViewTransitioning` bloquea nuevos cambios mientras hay una animación en curso
- Evita comportamientos extraños si el usuario hace clic rápidamente en múltiples vistas

### Transición Suave
- El uso de `transform` en lugar de `position` asegura animaciones aceleradas por GPU
- La combinación de opacidad y deslizamiento crea una transición fluida y profesional

### Consistencia Visual
- Todas las vistas usan la misma animación
- El tiempo de 300ms es suficiente para ser perceptible pero no molesto
- La dirección de deslizamiento (derecha → izquierda) sugiere avance/progreso

## 📱 Compatibilidad

- ✅ **Escritorio**: Animaciones fluidas
- ✅ **Tablets**: Rendimiento óptimo
- ✅ **Móviles**: Animaciones suaves sin lag

## 🎨 Personalización

### Ajustar Duración
Cambiar el valor en tres lugares:
1. `setTimeout` en `handleViewChange`: `300` ms
2. CSS `animation-duration`: `0.3s`

### Ajustar Distancia de Deslizamiento
Modificar los valores de `translateX` en los keyframes:
- Entrada: `translateX(20px)` (desde la derecha)
- Salida: `translateX(-20px)` (hacia la izquierda)

### Cambiar Dirección
Para invertir la dirección de deslizamiento (izquierda → derecha):
- Entrada: cambiar `20px` a `-20px`
- Salida: cambiar `-20px` a `20px`

## 🧪 Pruebas Recomendadas

1. **Navegación rápida**: Hacer clic en diferentes vistas rápidamente
2. **Todas las vistas**: Probar transiciones entre todas las combinaciones
3. **Dispositivos móviles**: Verificar que no haya lag
4. **Modo oscuro**: Asegurar que las animaciones se vean bien en ambos temas

## 📝 Notas Adicionales

- Las animaciones usan `transform` y `opacity` para mejor rendimiento
- Se usa `animation-fill-mode: both` para mantener estilos antes/después
- La animación es compatible con las demás animaciones del sistema (modales, login, etc.)

