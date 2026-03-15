# 🛒 SuperCart — Comparador Inteligente de Supermercados

> Aplicación web con acceso a los datos de productos de múltiples supermercados para ayudarte a hacer la compra más inteligente, económica y eficiente.

---

## 1. Idea de Proyecto

**SuperCart** es una aplicación web que conecta con las APIs de varios de los supermercados más populares (Lidl, DIA, Consum, etc.) y permite al usuario buscar y comparar productos entre ellos en tiempo real.

**Problema que resuelve:** Actualmente, para comparar precios o encontrar la mejor relación calidad-precio entre supermercados, el usuario tiene que visitar varias webs o apps por separado. SuperCart centraliza toda esa información en un único lugar, permitiendo añadir funcionalidades que facilitan la labor de realizar la compra.

![manLookingAtPricesPhone](./img/manLookingAtPricesPhone.jpg)

**A quién va dirigido:** A ***cualquier persona*** que quiera optimizar su compra para casa ahorrando dinero, tiempo y esfuerzo — especialmente familias y personas con presupuesto ajustado, como pueden ser estudiantes, jóvenes con escasa experiencia gestionando los quehaceres del hogar como hacer la compra, y muchos otros.

![confusedYoungsterShopping](./img/confusedYoungsterShopping.jpg)

**Propósito principal:** Proporcionar una herramienta que permita comparar productos por *precio*, *calidad*, *distancia* y *valoraciones de usuarios*, y además *planificar rutas de compra eficientes* según la ubicación del usuario. 

***Facilitar el proceso general de realizar la compra, ahorrar, hacer de este un proceso más eficiente, rápido y cómodo.***

---

## 2. Requisitos Funcionales

### Búsqueda y Comparación de Productos
- El usuario puede buscar un producto por nombre (ej: "leche entera") y ver resultados de todos los supermercados conectados simultáneamente.
- El sistema muestra detalles generales relevantes del producto, como, el precio, la marca, el supermercado de origen y la imagen de cada producto encontrado.
- **El usuario puede filtrar los resultados** por: precio (ascendente/descendente), distancia al supermercado, valoración media de usuarios, y disponibilidad.
- El sistema indica qué supermercados cercanos al usuario (según código postal o geolocalización) tienen ese producto disponible, ordenados por proximidad.

### Sistema de Valoraciones
- El usuario registrado puede escribir reseñas y puntuar productos (1–5 estrellas).
- El sistema muestra la valoración media de cada producto calculada a partir de las reseñas de los usuarios.
- El usuario puede ver el listado de reseñas de un producto antes de comprarlo.

### Carro de la Compra Inteligente
- El usuario puede guardar productos como favoritos.
- El sistema genera automáticamente un carro de la compra optimizado en base a los productos favoritos del usuario y al parámetro que el usuario priorice: menor precio total, mejor valoración, menor distancia, o una combinación.
- El usuario puede revisar y ajustar el carro generado antes de confirmarlo.

### Planificación de Ruta de Compra
- El usuario introduce su código postal o autoriza el uso de su geolocalización.
- El sistema calcula la ruta más eficiente entre los supermercados necesarios para completar su lista de la compra, minimizando el recorrido total.
- El usuario puede ver la ruta en un mapa interactivo con el orden de visita recomendado.

### Gestión de Usuario
- El usuario puede registrarse e iniciar sesión con email y contraseña.
- El usuario puede ver su historial de búsquedas, favoritos y reseñas publicadas.
- El usuario puede configurar sus preferencias de búsqueda (parámetros prioritarios por defecto).

---

## 3. Mockup Gráfico


**SuperCart - Home**
*Pantalla de búsqueda principal (barra de búsqueda + filtros + lista de resultados)*

![mockupHome](./img/mockupHome.PNG)


**SuperCart - Vista producto**
*Vista de detalle de producto (precio por supermercado, reseñas, mapa de tiendas cercanas)*

![mockupProductView](./img/productView.PNG)

**SuperCart - Carro inteligente**
*Panel del carro de la compra inteligente*

![mockupSmartCartFunctionality](./img/smartCartCarroInteligenteVista.PNG)

**SuperCart - Ruta inteligente**
*Vista de mapa con ruta optimizada*

![mockupSmartRoute](./img/smartRoute.PNG)

**SuperCart - Perfil usuario**
*Perfil de usuario y favoritos*

![mockupUserProfile](./img/userProfile.PNG)


## 4. Arquitectura y Tecnología

### Stack Tecnológico

| Capa | Tecnología | Motivo |
|------|-----------|--------|
| **Backend** | C# (.NET) | Migración desde el prototipo en Java; similitud de lenguaje y ecosistema robusto para APIs REST |
| **Frontend** | HTML, CSS, JavaScript | Base sólida sin dependencia de frameworks; posible incorporación de un framework ligero (Bootstrap) |
| **Base de datos** | Por definir (PostgreSQL / SQLite) | Almacenamiento de usuarios, favoritos y reseñas |
| **APIs externas** | APIs de Lidl, DIA, Consum, Mercadona, etc. | Fuente de datos de productos en tiempo real |
| **Geolocalización / Mapas** | API de Google Maps o Leaflet.js (OpenStreetMap) | Cálculo de distancias y visualización de rutas |

### Estructura de la Aplicación

```
SuperCart
├── Backend (C# / .NET)
│   ├── Capa de integración de APIs de supermercados
│   │   └── Normalización de respuestas → JSON unificado
│   ├── API REST propia (endpoints para frontend)
│   ├── Lógica de negocio (filtros, ranking, ruta óptima)
│   └── Base de datos (usuarios, reseñas, favoritos)
│
└── Frontend (HTML / CSS / JS)
    ├── Interfaz de búsqueda y comparación
    ├── Vista de mapa y ruta
    └── Gestión de cuenta y carro inteligente
```

### Flujo general

1. El usuario realiza una búsqueda desde el frontend.
2. El frontend hace una petición a la API REST del backend.
3. El backend consulta en paralelo las APIs de los supermercados, normaliza los datos y aplica los filtros solicitados.
4. El resultado se devuelve como JSON al frontend, que lo renderiza.

---