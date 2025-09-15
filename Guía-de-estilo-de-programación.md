### 1. Nomenclatura
#### Django:
* Modelos (PascalCase).
* Vistas basadas en clases (PascalCase).
* Funciones y variables (snake_case). 
* URLs (snake_case).
#### React:
* Componentes (PascalCase).
* Props y estados (camelCase).

### 2. Estructura de archivos
#### Django:
* models.py, views.py, serializers.py separados.
* urls.py para cada app.
#### React:
* src/components/: Componentes reutilizables.
* src/pages/: Páginas principales.
* src/services/: Llamadas a API.

### 3. Buenas prácticas
* Evitar código duplicado (DRY: Don’t Repeat Yourself).
* Manejo de errores consistente (try/except en Python, .catch en React).
* Validaciones claras en serializers de Django REST Framework
* Nombres semánticos y descriptivos para funciones, variables y componentes.