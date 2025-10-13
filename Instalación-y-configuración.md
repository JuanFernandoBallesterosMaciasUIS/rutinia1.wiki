## ⚙️ Instalación y configuración

### 📦 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** 20.15.1 o superior - [Descargar](https://nodejs.org/)
- **Python** 3.11 o superior - [Descargar](https://www.python.org/downloads/)
- **Git** - [Descargar](https://git-scm.com/downloads)
- Conexión a Internet (para MongoDB Atlas)

### 🚀 Instalación Paso a Paso

#### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/JuanFernandoBallesterosMaciasUIS/Rutinia-1.0.git
cd Rutinia-1.0
```

#### 2️⃣ Configurar Backend (Django + MongoDB)

```bash
# Navegar a la carpeta del backend
cd src/backend-django

# Crear entorno virtual
python -m venv venv

# Activar entorno virtual
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Windows CMD:
.\venv\Scripts\activate.bat
# Linux/Mac:
source venv/bin/activate

# Instalar dependencias
pip install -r requeriments.txt
```

#### 3️⃣ Crear Datos de Prueba (Opcional)

```bash
cd rutinia
..\venv\Scripts\python.exe create_sample_habits.py
```

Esto creará:
- 1 usuario de prueba (demo@rutinia.com)
- 1 categoría (Salud)
- 3 hábitos de ejemplo

#### 4️⃣ Configurar Frontend (React + Vite)

```bash
# Desde la raíz del proyecto
cd src/frontend-react

# Instalar dependencias
npm install
```

### ▶️ Ejecución del Proyecto

#### Opción 1: Script Automático (Windows - Recomendado)

```bash
cd src
.\start-all.bat
```

Este script abre automáticamente:
- ✅ Django en `http://localhost:8000`
- ✅ React en `http://localhost:5173`

#### Opción 2: Manual (Dos Terminales)

**Terminal 1 - Backend:**
```bash
cd src/backend-django
.\venv\Scripts\Activate.ps1  # Windows
# source venv/bin/activate   # Linux/Mac
cd rutinia
python manage.py runserver
```

**Terminal 2 - Frontend:**
```bash
cd src/frontend-react
npm run dev
```

### 🌐 Acceder a la Aplicación

## 🌐 URLs Importantes

| Servicio | URL |
|----------|-----|
| **Aplicación React** | http://localhost:5173 |
| **API Django** | http://localhost:8000/api/ |
| **Hábitos** | http://localhost:8000/api/habitos/ |
| **Categorías** | http://localhost:8000/api/categorias/ |
| **Usuarios** | http://localhost:8000/api/usuarios/ |
| **Desde celular** | http://ip:5173 |

---

## 📱 Acceso desde Celular

1. Asegúrate de estar en la **misma red WiFi**
2. En la terminal de React, busca la línea que dice **`Network:`**
3. Usa esa URL en el navegador de tu celular

**Ejemplo:** `http://192.168.1.30:5173`

- **Aplicación Web:** `http://localhost:5173`
- **API REST:** `http://localhost:8000/api/`
- **Desde celular (misma WiFi):** Buscar URL "Network" en la terminal de React

### 📡 API Endpoints Principales

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/habitos/` | Listar todos los hábitos |
| `POST` | `/api/habitos/` | Crear nuevo hábito |
| `GET/PUT/DELETE` | `/api/habitos/{id}/` | Ver/Editar/Eliminar hábito |
| `GET/POST` | `/api/categorias/` | Gestionar categorías |
| `GET/POST` | `/api/registros/` | Registros de hábitos completados |

### 🔧 Solución de Problemas

**Error: "ModuleNotFoundError: No module named 'django'"**
```bash
cd src/backend-django
.\venv\Scripts\Activate.ps1
pip install -r requeriments.txt
```

**Error: "CORS policy blocked"**
- Verifica que `django-cors-headers` esté instalado
- Confirma que `'corsheaders'` esté en `INSTALLED_APPS` en `settings.py`

**No se muestran hábitos:**
- Verifica que Django esté corriendo: `http://localhost:8000/api/habitos/`
- Revisa la consola del navegador (F12)
- Ejecuta el script de datos de prueba