# Arquitectura recomendada para una aplicación Django

Este documento describe una **arquitectura limpia, escalable y profesional** para aplicaciones desarrolladas con Django, pensada tanto para proyectos pequeños como para aplicaciones que crecerán en el tiempo.

La propuesta sigue buenas prácticas del ecosistema Django y experiencia real en proyectos de producción.

---

## 1. Principios de arquitectura en Django

Antes de hablar de carpetas, es importante entender los principios:

- **Separación de responsabilidades**: cada app cumple una función clara.
- **Modularidad**: las apps deben ser reutilizables.
- **Escalabilidad**: la estructura debe soportar crecimiento.
- **Legibilidad**: el código debe ser fácil de entender y mantener.
- **Convenciones Django**: no luchar contra el framework.

---

## 2. Estructura general del proyecto

Estructura recomendada:

```
project_root/
├── manage.py
├── requirements.txt
├── .env
├── .gitignore
├── config/
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── local.py
│   │   └── production.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── users/
│   ├── clientes/
│   ├── profesionales/
│   └── core/
└── static/
```

---

## 3. Carpeta `config/` (proyecto Django)

Contiene la **configuración global** del proyecto.

### 3.1 Settings por entorno

Separar settings es una práctica profesional.

```
config/settings/
├── base.py
├── local.py
└── production.py
```

- `base.py`: configuración común
- `local.py`: desarrollo (DEBUG=True)
- `production.py`: producción (seguridad, performance)

Esto permite cambiar de entorno sin modificar código.

---

## 4. Carpeta `apps/` (dominio del negocio)

Cada carpeta representa una **app Django**, enfocada en una responsabilidad.

Ejemplo:

- `users`: autenticación y usuarios
- `clientes`: lógica de clientes
- `profesionales`: profesionales, secretarias, etc.
- `core`: utilidades compartidas

---

## 5. Estructura interna de una app

Estructura recomendada para cada app:

```
clientes/
├── __init__.py
├── admin.py
├── apps.py
├── models/
│   ├── __init__.py
│   ├── cliente.py
│   └── direccion.py
├── services/
│   └── cliente_service.py
├── selectors/
│   └── cliente_selector.py
├── views/
│   ├── __init__.py
│   └── cliente_views.py
├── serializers.py
├── urls.py
├── tests/
│   └── test_clientes.py
└── migrations/
```

---

## 6. Capas de la aplicación

### 6.1 Models

- Solo definición de datos
- Sin lógica de negocio compleja

### 6.2 Selectors

- Consultas a la base de datos
- Centralizan filtros y `querysets`

### 6.3 Services

- Lógica de negocio
- Creación, actualización, validaciones

### 6.4 Views

- Reciben requests
- Llaman a services/selectors
- Devuelven responses

Esto evita vistas gigantes y código acoplado.

---

## 7. URLs

Cada app define sus propias URLs:

```
clientes/urls.py
```

El proyecto principal las incluye:

```
path('clientes/', include('apps.clientes.urls'))
```

---

## 8. Archivos estáticos y media

```
static/
media/
```

Configurados desde `settings` y servidos correctamente según el entorno.

---

## 9. Variables de entorno

Usar `.env` para:

- SECRET_KEY
- DATABASE_URL
- DEBUG
- Credenciales

Nunca hardcodear secretos.

---

## 10. Base de datos

- Desarrollo: SQLite
- Producción: PostgreSQL

Siempre manejar migraciones correctamente.

---

## 11. Testing

- Tests por app
- Tests unitarios y de servicios

```
pytest / django.test
```

---

## 12. Resumen

Esta arquitectura:

- Escala bien
- Es mantenible
- Sigue buenas prácticas
- Es usada en proyectos reales

No es obligatoria, pero **es una base sólida profesional**.

---

Si el proyecto crece, se pueden agregar:
- Celery
- Redis
- API REST
- Microservicios

