# Guía de Trabajo con Git Flow

## Ramas Clave en Gitflow

![Ramas clave](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*DP6lyl0o0IiHLmuJxYtGUQ.png)

Figura creada por [davidregalado255.medium.com](https://davidregalado255.medium.com/qu%C3%A9-es-gitflow-36dc19b5b8ec)


## Introducción
**Git Flow** es una estrategia de ramificación que organiza el ciclo de vida del desarrollo del software.  
Permite manejar nuevas funcionalidades, versiones, correcciones y lanzamientos de forma ordenada y paralela.

---

## Ramas principales

### `master` (rama de producción)
- Contiene solo versiones **estables** y **liberadas**.
- Cada commit en esta rama debe corresponder a una **versión publicada**.
- Los tags (`v0.1.0`, `v0.1.1`, etc.) se crean aquí.

### `develop` (rama de desarrollo)
- Es la base del desarrollo continuo.
- Contiene el código más reciente que se integrará en la próxima versión estable.
- A partir de esta rama se crean las **features** (nuevas funcionalidades).

---

## Ramas de soporte

### 1. `feature/*`
**Objetivo:** desarrollar nuevas funcionalidades o mejoras.

**Se crea desde:** `develop`  
**Se fusiona en:** `develop`

```bash
git checkout develop
git checkout -b feature/nueva-funcionalidad
```

Trabaja, haz commits y luego fusiona:
```bash
git checkout develop
git merge feature/nueva-funcionalidad
git branch -d feature/nueva-funcionalidad
```

---

### 2. `release/*`
**Objetivo:** preparar una nueva versión para producción.

**Se crea desde:** `develop`  
**Se fusiona en:** `master` y `develop`

```bash
git checkout develop
git checkout -b release/v0.1.0
```

Durante esta etapa se corrigen errores menores y se ajustan detalles de versión (documentación, número de versión, etc.).

Una vez lista:
```bash
git checkout master
git merge release/v0.1.0
git tag -a v0.1.0 -m "Versión 0.1.0"

git checkout develop
git merge release/v0.1.0
git branch -d release/v0.1.0
```

---

### 3. `hotfix/*`
**Objetivo:** corregir errores críticos en producción.

**Se crea desde:** `master`  
**Se fusiona en:** `master` y `develop`

```bash
git checkout master
git checkout -b hotfix/h1
```

Después de aplicar la corrección:
```bash
git commit -am "Corrección crítica"
git checkout master
git merge hotfix/h1
git tag -a v0.1.1 -m "Hotfix 0.1.1"

git checkout develop
git merge hotfix/h1
git branch -d hotfix/h1
```

---

### 4. `bugfix/*`
**Objetivo:** corregir errores no críticos durante el desarrollo o la fase de release.  

**Se crea desde:** `develop` o `release/*`  
**Se fusiona en:** la rama desde la cual se creó.

Ejemplo:
```bash
git checkout release/v0.1.0
git checkout -b bugfix/b1
```

---

## Flujo completo de trabajo

1. **Crear una feature** → rama `feature/*` desde `develop`.
2. **Finalizar feature** → merge a `develop`.
3. **Preparar lanzamiento** → rama `release/*` desde `develop`.
4. **Liberar versión** → merge de `release/*` en `master` y `develop` + crear tag.
5. **Corregir en producción** → rama `hotfix/*` desde `master`, luego merge en `master` y `develop`.

---

## Diagrama de referencia

El siguiente diagrama representa visualmente el flujo:

> (Incluye aquí la imagen del diagrama de Git Flow)

```
master
│
├── develop
│   ├── feature/f1
│   ├── feature/f2
│   └── release/v0.1.0
│        ├── bugfix/b1
│        └── bugfix/b2
│
└── hotfix/h1
```

---

## Recomendaciones

- Mantén `develop` actualizado con los merges más recientes.  
- Usa **nombres descriptivos** para tus ramas.  
- Antes de crear una nueva rama, asegúrate de tener la base actualizada:
  ```bash
  git pull origin develop
  ```
- Elimina ramas que ya fueron integradas para mantener el repositorio limpio.  

