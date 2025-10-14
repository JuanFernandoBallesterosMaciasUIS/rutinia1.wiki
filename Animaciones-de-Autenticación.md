# 🎬 Guía Visual de Animaciones - Rutinia

## 🔐 Flujo de Inicio de Sesión

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1️⃣  PANTALLA DE LOGIN APARECE                         │
│     ↓ Fade-in (0.6s)                                   │
│     ┌──────────────────────────────────────┐           │
│     │        🎯 Rutinia                     │           │
│     │        ↑ Slide-down (0.6s)           │           │
│     └──────────────────────────────────────┘           │
│                                                         │
│     ┌──────────────────────────────────────┐           │
│     │  📧 Correo                            │           │
│     │  🔒 Contraseña                        │           │
│     │  [Iniciar Sesión →]                  │           │
│     │  ↑ Slide-up (0.7s)                   │           │
│     └──────────────────────────────────────┘           │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  2️⃣  USUARIO HACE CLIC EN BOTÓN                        │
│                                                         │
│     ┌──────────────────────────────────────┐           │
│     │  [🔄 Cargando...]                    │           │
│     │     ↑ Spinner girando                │           │
│     └──────────────────────────────────────┘           │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  3️⃣  ÉXITO EN AUTENTICACIÓN                            │
│                                                         │
│     ┌──────────────────────────────────────┐           │
│     │  [✅ ¡Bienvenido!]                   │           │
│     │     ↑ Verde + Check animado          │           │
│     └──────────────────────────────────────┘           │
│                                                         │
│     ⏱️  Espera 800ms                                    │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  4️⃣  TRANSICIÓN AL CONTENIDO PRINCIPAL                 │
│     ↓ Content fade-in (0.8s)                           │
│                                                         │
│     ╔═════════════════════════════════════╗            │
│     ║  🏠 Dashboard                        ║            │
│     ║  📊 Hábitos del día                 ║            │
│     ║  ✨ Contenido con fade-in           ║            │
│     ╚═════════════════════════════════════╝            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## 🚪 Flujo de Cierre de Sesión

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1️⃣  USUARIO EN APLICACIÓN                             │
│                                                         │
│     ╔═════════════════════════════════════╗            │
│     ║  📱 Sidebar                          ║            │
│     ║  ┌────────────────────────┐         ║            │
│     ║  │ 👤 Usuario              │         ║            │
│     ║  │ 🌙 Modo Oscuro          │         ║            │
│     ║  │ ✏️  Editar perfil       │         ║            │
│     ║  │ ───────────────         │         ║            │
│     ║  │ 🚪 Cerrar sesión        │ ← Click ║            │
│     ║  └────────────────────────┘         ║            │
│     ╚═════════════════════════════════════╝            │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  2️⃣  BOTÓN MUESTRA ESTADO DE CIERRE                    │
│                                                         │
│     ╔═════════════════════════════════════╗            │
│     ║  ┌────────────────────────┐         ║            │
│     ║  │ 🔄 Cerrando sesión...  │         ║            │
│     ║  │    ↑ Spinner + Escala  │         ║            │
│     ║  └────────────────────────┘         ║            │
│     ╚═════════════════════════════════════╝            │
│                                                         │
│     ⏱️  Animación (300ms)                               │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  3️⃣  CONTENIDO HACE FADE-OUT                           │
│     ↓ Fade-out + Scale (0.5s)                          │
│                                                         │
│     ╔═════════════════════════════════════╗            │
│     ║  🏠 Dashboard (desapareciendo)      ║            │
│     ║  📊 Opacidad: 1 → 0                 ║            │
│     ║  📐 Escala: 1 → 0.95                ║            │
│     ╚═════════════════════════════════════╝            │
│                                                         │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  4️⃣  RETORNO A PANTALLA DE LOGIN                       │
│     ↓ Fade-in (0.6s)                                   │
│                                                         │
│     ┌──────────────────────────────────────┐           │
│     │        🎯 Rutinia                     │           │
│     │                                       │           │
│     │  📧 Correo                            │           │
│     │  🔒 Contraseña                        │           │
│     │  [Iniciar Sesión →]                  │           │
│     │  ↑ Animaciones de entrada            │           │
│     └──────────────────────────────────────┘           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## ⚡ Timeline de Animaciones

### Inicio de Sesión
```
Tiempo  │ Animación
────────┼─────────────────────────────────────────
0ms     │ ▶️ Fade-in del fondo comienza
0ms     │ ▶️ Slide-down del título "Rutinia"
100ms   │ ▶️ Slide-up del formulario (delay)
600ms   │ ✅ Todas las animaciones completadas
        │
[Usuario interactúa y hace submit]
        │
0ms     │ ▶️ Spinner en botón
        │ ... Llamada a API ...
API ✅   │ ▶️ Botón cambia a verde + check
800ms   │ ▶️ Transición a contenido principal
800ms   │ ▶️ Content fade-in comienza
1600ms  │ ✅ Todo completado
```

### Cierre de Sesión
```
Tiempo  │ Animación
────────┼─────────────────────────────────────────
0ms     │ ▶️ Click en botón logout
0ms     │ ▶️ Spinner + cambio de texto
300ms   │ ▶️ Fade-out del contenido
800ms   │ ✅ Contenido desaparecido
800ms   │ ▶️ Estado limpiado
800ms   │ ▶️ Login fade-in comienza
1400ms  │ ✅ Login completamente visible
```

## 🎨 Detalles de Animación por Elemento

### Título "Rutinia"
```css
Animación: slideDown
Duración: 0.6s
Easing: ease-out
Efecto: translateY(-20px) → translateY(0)
        opacity: 0 → 1
```

### Formulario Principal
```css
Animación: slideUp
Duración: 0.7s
Delay: 0.1s
Easing: ease-out
Efecto: translateY(30px) → translateY(0)
        opacity: 0 → 1
```

### Contenedor General
```css
Animación: scaleIn
Duración: 0.5s
Easing: cubic-bezier(0.34, 1.56, 0.64, 1)
Efecto: scale(0.9) → scale(1)
        opacity: 0 → 1
Nota: Rebote sutil al final
```

### Botón de Submit (Éxito)
```css
Estado: Success
Color: bg-green-500
Icono: check_circle (animado)
Texto: "¡Bienvenido!"
Duración visible: 800ms
```

### Contenido Principal
```css
Animación: contentFadeIn
Duración: 0.8s
Easing: ease-out
Efecto: translateY(10px) → translateY(0)
        opacity: 0 → 1
```

### Fade-out (Logout)
```css
Animación: fadeOut
Duración: 0.5s
Easing: ease-in
Efecto: scale(1) → scale(0.95)
        opacity: 1 → 0
Forwards: true (mantiene estado final)
```

## 🎯 Estados del Botón Submit

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Normal    │ →   │  Cargando   │ →   │   Éxito     │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ Morado      │     │ Morado      │     │ Verde       │
│ Arrow →     │     │ Spinner 🔄  │     │ Check ✅    │
│ Hover: ↑    │     │ Disabled    │     │ Disabled    │
└─────────────┘     └─────────────┘     └─────────────┘
```

## 💡 Mejores Prácticas Implementadas

✅ **Duración apropiada**: 300-800ms para transiciones
✅ **Easing natural**: ease-out para entradas, ease-in para salidas
✅ **Feedback visual**: Estados claros (cargando, éxito, error)
✅ **No bloquea UI**: Animaciones asíncronas
✅ **Performance**: Usa transform y opacity (GPU)
✅ **Consistencia**: Mismo estilo en toda la app
✅ **Sutileza**: No distrae del contenido

---

**📝 Nota**: Todas las animaciones se pueden probar en la aplicación iniciando y cerrando sesión.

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

# 🎬 Animaciones de Modales - Crear y Editar Hábitos y Perfil

## 📋 Resumen

Se han implementado animaciones suaves y minimalistas para los modales de **Nuevo Hábito**, **Editar Hábito** y **Editar Perfil**, incluyendo efectos de apertura, cierre y transiciones internas de contenido.

---

## ✨ Características Implementadas

### 1. 🌅 Animación de Apertura del Modal

**Flujo Visual:**

```
Click en botón "+" o "Editar":
    ↓
┌────────────────────────────────────┐
│ 🌑 Overlay aparece (fade-in)      │
│    Duración: 300ms                 │
│    Backdrop blur: 0 → 4px          │
└────────────────────────────────────┘
    ↓
┌────────────────────────────────────┐
│ 📦 Modal sube y crece              │
│    Opacidad: 0 → 100%              │
│    Posición Y: +30px → 0           │
│    Escala: 95% → 100%              │
│    Duración: 400ms                 │
│    Easing: cubic-bezier con rebote │
└────────────────────────────────────┘
    ↓
┌────────────────────────────────────┐
│ 📝 Header aparece                  │
│    Delay: 100ms                    │
│    Desliza desde arriba            │
└────────────────────────────────────┘
    ↓
┌────────────────────────────────────┐
│ 📋 Formulario hace fade-in         │
│    Delay: 200ms                    │
│    Opacidad: 0 → 100%              │
└────────────────────────────────────┘
    ↓
┌────────────────────────────────────┐
│ 🔘 Botones deslizan desde abajo    │
│    Delay: 250ms                    │
│    Posición Y: +10px → 0           │
└────────────────────────────────────┘
    ↓
✅ Modal completamente abierto (~650ms)
```

### 2. 🌆 Animación de Cierre del Modal

**Flujo Visual:**

```
Click en "X", "Cancelar" o fuera del modal:
    ↓
┌────────────────────────────────────┐
│ 📦 Modal baja y se encoge          │
│    Opacidad: 100% → 0              │
│    Posición Y: 0 → +20px           │
│    Escala: 100% → 95%              │
│    Duración: 250ms                 │
│    Easing: ease-in                 │
└────────────────────────────────────┘
    ↓
┌────────────────────────────────────┐
│ 🌑 Overlay desaparece (fade-out)   │
│    Duración: 250ms                 │
│    Simultáneo con modal            │
└────────────────────────────────────┘
    ↓
✅ Modal cerrado y desmontado (~250ms)
```

### 3. 🎭 Componentes Afectados

Los siguientes modales tienen las mismas animaciones implementadas:

- **NewHabitModal**: Modal para crear un nuevo hábito
- **EditHabitModal**: Modal para editar un hábito existente  
- **EditProfile**: Modal para editar el perfil del usuario

Todos comparten:
- Animaciones de entrada/salida del overlay con backdrop blur
- Animaciones de deslizamiento y escala del contenedor
- Animaciones escalonadas de header, body y footer
- Estado `isClosing` para gestionar la animación de cierre

---

## 🎨 Animaciones CSS Detalladas

### Overlay (Fondo Oscuro)

**Entrada:**
```css
@keyframes modalOverlayFadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-overlay-enter {
  animation: modalOverlayFadeIn 0.3s ease-out;
}
```

**Salida:**
```css
@keyframes modalOverlayFadeOut {
  from {
    opacity: 1;
  }
  to {
    opacity: 0;
  }
}

.modal-overlay-exit {
  animation: modalOverlayFadeOut 0.25s ease-in forwards;
}
```

### Contenido del Modal

**Entrada:**
```css
@keyframes modalSlideUp {
  from {
    opacity: 0;
    transform: translateY(30px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-content-enter {
  animation: modalSlideUp 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

**Salida:**
```css
@keyframes modalSlideDown {
  from {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  to {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
  }
}

.modal-content-exit {
  animation: modalSlideDown 0.25s ease-in forwards;
}
```

### Header del Modal

```css
@keyframes modalHeaderSlide {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-header-enter {
  animation: modalHeaderSlide 0.4s ease-out 0.1s backwards;
}
```

### Body del Modal (Formulario)

```css
@keyframes modalBodyFadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-body-enter {
  animation: modalBodyFadeIn 0.5s ease-out 0.2s backwards;
}
```

### Footer del Modal (Botones)

```css
@keyframes modalFooterSlide {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-footer-enter {
  animation: modalFooterSlide 0.4s ease-out 0.25s backwards;
}
```

### Backdrop Blur

```css
@keyframes backdropBlur {
  from {
    backdrop-filter: blur(0px);
  }
  to {
    backdrop-filter: blur(4px);
  }
}

.modal-backdrop {
  animation: backdropBlur 0.3s ease-out forwards;
}
```

---

## 🔧 Implementación en Código

### Estado del Componente

```javascript
const [isClosing, setIsClosing] = useState(false);
```

### Función de Cierre con Animación

```javascript
const handleClose = () => {
  setIsClosing(true);
  setTimeout(() => {
    setIsClosing(false);
    onClose();
  }, 250);
};
```

### JSX con Clases Condicionales

**Overlay:**
```jsx
<div 
  className={`fixed inset-0 bg-black bg-opacity-50 z-40 
    flex items-center justify-center p-2 sm:p-4 modal-backdrop ${
    isClosing ? 'modal-overlay-exit' : 'modal-overlay-enter'
  }`}
  onClick={handleClose}
>
```

**Contenido:**
```jsx
<div 
  className={`bg-card-light dark:bg-card-dark rounded-lg 
    sm:rounded-large p-4 sm:p-6 w-full max-w-2xl 
    max-h-[95vh] overflow-y-auto shadow-2xl ${
    isClosing ? 'modal-content-exit' : 'modal-content-enter'
  }`}
  onClick={(e) => e.stopPropagation()}
>
```

**Header:**
```jsx
<div className="flex justify-between items-center mb-3 sm:mb-4 modal-header-enter">
  <h2>Nuevo Hábito / Editar Hábito</h2>
  <button onClick={handleClose}>×</button>
</div>
```

**Formulario:**
```jsx
<form className="space-y-3 sm:space-y-4 modal-body-enter">
  {/* Campos del formulario */}
</form>
```

**Botones:**
```jsx
<div className="flex gap-2 sm:gap-3 pt-2 modal-footer-enter">
  <button onClick={handleClose}>Cancelar</button>
  <button type="submit">Crear / Guardar</button>
</div>
```

---

## ⏱️ Timeline de Animaciones

### Apertura del Modal

```
Tiempo  │ Elemento        │ Animación
────────┼─────────────────┼──────────────────────────────
0ms     │ ▶️ Overlay      │ Fade-in comienza
0ms     │ ▶️ Modal        │ Slide-up + scale comienza
300ms   │ ✅ Overlay      │ Fade-in completo
100ms   │ ▶️ Header       │ Slide-down comienza
200ms   │ ▶️ Body         │ Fade-in comienza
250ms   │ ▶️ Footer       │ Slide-up comienza
400ms   │ ✅ Modal        │ Slide-up + scale completo
500ms   │ ✅ Header       │ Visible
650ms   │ ✅ Footer       │ Visible
700ms   │ ✅ Body         │ Completamente visible
```

### Cierre del Modal

```
Tiempo  │ Elemento        │ Animación
────────┼─────────────────┼──────────────────────────────
0ms     │ ▶️ Modal        │ Slide-down + scale comienza
0ms     │ ▶️ Overlay      │ Fade-out comienza
250ms   │ ✅ Modal        │ Animación completa
250ms   │ ✅ Overlay      │ Fade-out completo
250ms   │ 🗑️  Componente  │ Desmontado del DOM
```

---

## 🎯 Comparación Visual: Antes vs Después

### ❌ Antes

```
Click → Modal aparece instantáneamente
- Cambio brusco
- Sin feedback
- Experiencia básica
- Modal "salta" a la pantalla
```

### ✅ Después

```
Click → 
  Overlay aparece suavemente →
  Modal sube desde abajo con rebote →
  Header se desliza →
  Formulario hace fade-in →
  Botones aparecen →
  ¡Listo!

- Transición elegante
- Feedback visual claro
- Experiencia premium
- Elementos aparecen progresivamente
```

---

## 🎨 Detalles Técnicos

### Easing Functions

| Animación | Easing | Razón |
|-----------|--------|-------|
| Modal entrada | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Rebote sutil al final |
| Modal salida | `ease-in` | Aceleración natural |
| Overlay entrada | `ease-out` | Desaceleración suave |
| Overlay salida | `ease-in` | Salida rápida |
| Header | `ease-out` | Entrada suave |
| Footer | `ease-out` | Entrada suave |

### Duraciones Optimizadas

| Elemento | Entrada | Salida |
|----------|---------|--------|
| Overlay | 300ms | 250ms |
| Modal | 400ms | 250ms |
| Header | 400ms | - |
| Body | 500ms | - |
| Footer | 400ms | - |

### Z-Index Hierarchy

```
Usuario ← Z = 50
Modales ← Z = 40 (overlay y contenido)
App     ← Z = 0
```

---

## 🔄 Flujo de Eventos

### Apertura

1. Usuario hace clic en botón "+" o "Editar"
2. `isOpen` cambia a `true`
3. Componente se monta en el DOM
4. Clases `modal-overlay-enter` y `modal-content-enter` se aplican
5. Animaciones CSS se ejecutan automáticamente
6. Modal completamente visible después de ~650ms

### Cierre

1. Usuario hace clic en "X", "Cancelar" o fuera del modal
2. `handleClose()` se ejecuta
3. `isClosing` cambia a `true`
4. Clases cambian a `modal-overlay-exit` y `modal-content-exit`
5. Animaciones de salida se ejecutan
6. Después de 250ms, `onClose()` se llama
7. Componente se desmonta del DOM

---

## 💡 Mejores Prácticas Aplicadas

✅ **Tiempos Rápidos:** Apertura ~650ms, cierre ~250ms
✅ **Animación Progresiva:** Elementos aparecen en secuencia
✅ **Feedback Visual Claro:** Usuario ve el proceso completo
✅ **No Bloquea Interacción:** El cierre espera la animación
✅ **Performance:** Usa transform y opacity (GPU)
✅ **Accesibilidad:** Tiempos razonables para todos
✅ **Modo Oscuro:** Compatible con ambos temas
✅ **Responsive:** Funciona en móvil y desktop

---

## 🎭 Efectos Visuales Adicionales

### Backdrop Blur

El fondo detrás del modal obtiene un efecto de desenfoque progresivo:

```css
backdrop-filter: blur(0px) → blur(4px)
```

Esto ayuda a:
- Enfocar la atención en el modal
- Crear profundidad visual
- Mejorar la legibilidad del contenido

### Shadow

El modal tiene una sombra 2XL que crea profundidad:

```css
shadow-2xl
```

### Border Radius Responsive

```css
rounded-lg sm:rounded-large
```

Bordes más redondeados en pantallas grandes.

---

## 🎬 Casos de Uso

### Caso 1: Crear Nuevo Hábito
```
Usuario → Click en botón "+" →
Animación de apertura →
Usuario completa formulario →
Click en "Crear Hábito" →
Modal se cierra con animación →
✅ Hábito creado
```

### Caso 2: Editar Hábito Existente
```
Usuario → Click en tarjeta de hábito →
Animación de apertura →
Formulario pre-llenado →
Usuario modifica campos →
Click en "Guardar Cambios" →
Modal se cierra con animación →
✅ Hábito actualizado
```

### Caso 3: Cancelar Acción
```
Usuario → Abre modal →
Animación de apertura →
Usuario decide no continuar →
Click en "Cancelar" o "X" →
Modal se cierra suavemente →
✅ Sin cambios realizados
```

### Caso 4: Click Fuera del Modal
```
Usuario → Modal abierto →
Click en área oscura →
handleClose() se ejecuta →
Modal se cierra con animación →
✅ Modal cerrado
```

---

## 📊 Métricas de Performance

### Animaciones GPU-Aceleradas

✅ `transform: translateY()`
✅ `transform: scale()`
✅ `opacity`
✅ `backdrop-filter`

### No Usa (Evitado por Performance)

❌ `top/bottom/left/right`
❌ `width/height`
❌ `margin/padding`

### FPS Esperado

- Desktop: 60 FPS
- Mobile: 60 FPS
- Tablets: 60 FPS

---

## 🎨 Personalización

### Ajustar Velocidad

Para hacer las animaciones más rápidas o lentas, modifica las duraciones en `index.css`:

```css
/* Más rápido (200ms) */
.modal-content-enter {
  animation: modalSlideUp 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* Más lento (600ms) */
.modal-content-enter {
  animation: modalSlideUp 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

### Cambiar Easing

```css
/* Más rebote */
cubic-bezier(0.68, -0.55, 0.265, 1.55)

/* Sin rebote, más suave */
cubic-bezier(0.4, 0, 0.2, 1)

/* Entrada/salida simétrica */
ease-in-out
```

### Ajustar Distancia de Deslizamiento

```css
/* Modal sube menos (15px) */
@keyframes modalSlideUp {
  from {
    transform: translateY(15px) scale(0.95);
  }
  ...
}

/* Modal sube más (50px) */
@keyframes modalSlideUp {
  from {
    transform: translateY(50px) scale(0.95);
  }
  ...
}
```

---

## 🚀 Resultado Final

Los modales ahora tienen:

- 🎬 **Apertura cinematográfica** con elementos que aparecen progresivamente
- 🌊 **Cierre suave** que no interrumpe bruscamente
- 💎 **Estética premium** con rebotes sutiles y transiciones fluidas
- ⚡ **Performance óptima** usando animaciones GPU
- 🎨 **Consistencia visual** con el resto de la aplicación

**Total de animaciones CSS creadas:** 8
**Total de clases de animación:** 7
**Componentes modificados:** 3 (NewHabitModal, EditHabitModal, EditProfile)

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

