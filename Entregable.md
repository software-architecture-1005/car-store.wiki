![alt](url)### 1. Logo equipo
<img src="https://github.com/user-attachments/assets/0e7a2a00-2ae1-4d12-bc48-9a64da17d66f" alt="Logo" width="200" height="200">

### 2. Modelo verbal definitivo
**AUTOMATCH** es una plataforma de comercio electrónico especializada en la venta de vehículos. Se encarga de gestionar usuarios, concesionarios, expertos y carros, para que su única preocupación sea identificar el auto ideal.
#### Entidades:
* **Usuario (User):** Representa a las personas que interactúan con la plataforma (atributos: usuario, nombre, apellido, correo electrónico, contraseña, rol, es staff y es súper usuario).
* **Rol (Role):** Define la intención del usuario con la plataforma (atributo: nombre).
* **Concesionario (Dealer):** Representa a los vendedores asociados a la plataforma (atributos: nombre, número de celular, dirección y está verificado).
* **Experto (Expert):** Usuario encargado de la asesoría sobre vehículos, con un área de especialidad (atributo: especialidad). 
* **Comprador (Buyer):** Usuario principal de la plataforma (atributos: perfil de uso y preferencias).
* **Vehículo (Vehicle):** Producto principal de la tienda, tiene asociado una marca, categoría y múltiples reseñas (atributos: modelo, año, color y precio).
* **Marca (Make):** Identifica la marca del vehículo (atributo: name).
* **Categoría (Category):** Clasifica los vehículos según sus características principales (atributo: name).
* **Reseña (Review):** Permite a los usuarios calificar los vehículos (atributos: título, contenido, calificación y fecha de creación).
* **Especificaciones del Vehículo (VehicleSpecification):** Contiene los detalles técnicos del vehículo.
* **Carrito de Compra (Cart):** Asociado a un usuario (Buyer), contiene múltiples items que representan vehículos (atributo: fecha de creación).
* **Item del Carrito (CartItem):** Contiene al vehículo y le asocia una cantidad (atributo: cantidad).
#### Relaciones Clave:
* Un Usuario puede tener múltiples Roles (relación muchos a muchos).
* Un Usuario puede ser un Experto, Concesionario o comprador.
* Un Vehículo pertenece a una Marca y a una Categoría (relación uno a muchos).
* Un Vehículo tiene unas especificaciones técnicas (relación uno a uno).
* Un Vehículo puede tener múltiples Reseñas (relación uno a muchos).
* Un Carrito contiene múltiples items (relación uno a muchos), cada item asociado a un vehículo.


### 3. Diagrama de clases
![Diagrama de clases](https://github.com/user-attachments/assets/0c82f036-284d-4d17-9877-b5f764293004)


### 4. Diagrama de arquitectura
![Deployment-Deployment](https://github.com/user-attachments/assets/d22620b5-725f-45b8-9a3c-32b1d1b0f4a4)
