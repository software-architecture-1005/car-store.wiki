### 1. Reglas Generales
* Todos los elementos deben tener nombres descriptivos.
* Los commits deben describir adecuadamente el cambio realizado.
* Cada push debe ir acorde con la "Guía de estilo de programación".

### 2. Reglas para Modelos (DRF)
* A excepción del User, todos los modelos deben extender models.Model.
* Los nombres de los modelos deben usar PascalCase.
* Los atributos de los modelos deben usar snake_case.
* Implementar __str__ cuando sea relevante.
* Implementar Meta cuando sea relevante, haciendo un adecuado uso de opciones adicionales como verbose_name, verbose_name_plural y ordering. 

### 3. Reglas para Vistas (DRF)
* Todas las vistas basadas en clases deben usar PascalCase.
* Todas las vistas deben extender viewsets.ModelViewSet.
* Todas las vistas deben tener el queryset y el serializer_class.
* Hacer un adecuado uso del decorador @action para definir acciones personalizadas.

### 4. Reglas para URLs (DRF)
* El usuario interactúa únicamente con URLs que inician por car-store/api/v1.
* Evitar rutas duplicadas o ambiguas.

### 5. Reglas para React
* Todos los componentes deben usar PascalCase.
* Todas las llamadas a la API de Django deben estar centralizadas en la carpeta src/services.
* La navegación de la pagina debe estar centralizada en src/components/Header.jsx y src/App.jsx.
* Hooks deben seguir las reglas de React (useEffect, useState).

### 6. Reglas para Funciones y Variables
* Nombres de funciones y variables en snake_case (Python) y camelCase (JS).
* Variables y funciones deben tener nombres significativos, evitando abreviaturas ambiguas.