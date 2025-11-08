# Convenciones de nombres de ramas

Para mantener el repositorio organizado, todas las ramas deben seguir
estas convenciones de nombres.

> Se recomienda leer [Git flow](https://github.com/JuanFernandoBallesterosMaciasUIS/rutinia1/wiki/Git-flow), para entender el flujo de trabajo y uso de ramas.

------------------------------------------------------------------------

## Reglas generales

-   Usar **minúsculas**.\
-   Separar palabras con **guiones medios (`-`)**.\
-   El nombre debe ser **descriptivo y breve**.\
-   Evitar caracteres especiales o espacios.

------------------------------------------------------------------------

## Tipos de ramas

### 1. Rama principal

-   `main` → Rama estable en producción.

### 2. Ramas de desarrollo

-   `develop` → Rama de integración para nuevas funcionalidades.

### 3. Ramas de funcionalidades

-   Formato:

        feature/<descripcion>

-   Ejemplos:

    -   `feature/login-api`\
    -   `feature/add-dark-mode`

### 4. Ramas de corrección de errores

-   Formato:

        fix/<descripcion>

-   Ejemplos:

    -   `fix/navbar-responsive`\
    -   `fix/user-authentication`

### 5. Ramas de hotfix (errores críticos en producción)

-   Formato:

        hotfix/<descripcion>

-   Ejemplos:

    -   `hotfix/payment-crash`\
    -   `hotfix/email-sending`


### 6. Ramas de mantenimiento / tareas menores

-   Formato:

        chore/<descripcion>

-   Ejemplos:

    -   `chore/update-readme`\
    -   `chore/config-eslint`

### 7. Ramas de pruebas

-   Formato:

        test/<descripcion>

-   Ejemplos:

    -   `test/api-endpoints`\
    -   `test/user-flow`

------------------------------------------------------------------------

## Ejemplos de nombres correctos

 `feature/user-profile`\
 `fix/cart-bug`\
 `chore/update-docs`

## Ejemplos de nombres incorrectos

 `Feature_UserProfile`\
 `BugfixCart`\
 `nueva-rama`

------------------------------------------------------------------------

> Cada vez que se cree una nueva rama, debe partir de la rama adecuada
(`main` o `develop`, según la metodología usada).
