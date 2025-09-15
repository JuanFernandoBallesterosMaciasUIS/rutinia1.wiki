## **Convenciones de nombres para commits en Git**

### 1. **Formato sugerido**
```text
tipo: descripción corta
```
Ejemplos:
```text
feat: agregar formulario de registro
fix: corregir error en validación de email
docs: actualizar README
refactor: simplificar función de login
test: agregar tests para módulo de usuarios
chore: actualizar dependencias del proyecto
```

### 2. **Tipos comunes de commits**
- **feat** → Nueva funcionalidad
- **fix** → Corrección de errores
- **docs** → Cambios en documentación
- **style** → Cambios de formato sin afectar código
- **refactor** → Refactorización del código
- **test** → Agregar o modificar pruebas
- **chore** → cuando haces tareas de organización, configuración, estructura, dependencias.

### 3. **Escribe en presente e imperativo**
- **Mal:** `fixed the bug in login form`
- **Bien:** `fix: corregir bug en formulario de login`

### 4. **Limita la descripción a 50 caracteres**
Sé breve y claro en el mensaje principal del commit.

### 5. **Convenciones más completas (opcional)**
Formato de *Conventional Commits*:
```text
tipo(scope): descripción corta
```
Ejemplos:
```text
feat(auth): agregar recuperación de contraseña
fix(dashboard): corregir error de carga en panel de admin
```

### **Resumen rápido para hacer commits**
```sh
git commit -m "feat: agregar botón de cerrar sesión"
```
ó
```sh
git commit -m "fix(api): corregir error de autenticación"
```

---