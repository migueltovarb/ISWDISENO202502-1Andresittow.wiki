# Sistema de Gestión de Inventarios

## Introducción

El Sistema de Gestión de Inventarios es una aplicación diseñada para optimizar el control de productos, categorías, proveedores y movimientos dentro de un almacén. Su objetivo principal es proporcionar una herramienta intuitiva, confiable y escalable que permita administrar de forma eficiente los recursos de un entorno comercial o académico, garantizando la trazabilidad de cada operación y la disponibilidad de información en tiempo real.

El sistema ofrece funcionalidades clave como autenticación y control de accesos mediante roles, gestión integral de productos y categorías, registro de movimientos de inventario (entradas, salidas y ajustes), y generación de reportes y alertas automáticas cuando el stock de un producto alcanza niveles críticos.

Desarrollado bajo una arquitectura basada en microservicios modulares, con Spring Boot en el backend, MongoDB como base de datos NoSQL, y una posible interfaz en React + Next.js para el frontend, este proyecto implementa principios de Clean Architecture y SOLID, asegurando mantenibilidad, escalabilidad y un desarrollo orientado a buenas prácticas profesionales.

## Análisis del Proyecto
## Contexto del Problema

En muchos almacenes o pequeños negocios, el control de inventarios se realiza mediante hojas de cálculo o registros manuales, lo que provoca pérdida de tiempo, errores humanos y falta de visibilidad del estado real del stock. Además, la ausencia de alertas automáticas o reportes precisos dificulta la toma de decisiones y la gestión adecuada del abastecimiento.

El sistema propuesto busca resolver estas problemáticas ofreciendo un entorno digital centralizado, donde la información esté actualizada, sea accesible desde cualquier lugar y permita un monitoreo constante del inventario.

## Propósito del Sistema

El propósito del sistema es automatizar la gestión del inventario, permitiendo registrar, consultar, modificar y controlar productos, proveedores y movimientos de manera segura y ordenada. Asimismo, busca reducir errores humanos, optimizar los tiempos de operación y generar reportes que faciliten la toma de decisiones.

## Alcance

El sistema cubrirá los siguientes procesos principales:

* Autenticación y autorización de usuarios con distintos roles.

* Gestión completa de productos, categorías y proveedores.

* Registro de movimientos de inventario (entradas, salidas, ajustes).

* Generación de reportes y alertas automáticas.

* Administración de usuarios y roles (solo para administradores).

No incluye en esta versión inicial la integración con sistemas externos de facturación o ERP.

## Beneficiarios

* Administrador: Control total del sistema y gestión de usuarios.

* Encargado de inventario (Manager): Operaciones de productos, movimientos y reportes.

* Visualizador (Viewer): Consulta de stock y reportes sin permisos de edición.

## Tecnologías a Utilizar

* Backend: Java 17 + Spring Boot

* Base de datos: MongoDB

* Frontend (opcional): React + Next.js

* Documentación: Swagger (OpenAPI) + Wiki GitHub

Control de versiones: Git y GitHub

## Restricciones

* El sistema debe funcionar en un entorno académico con recursos limitados.

* No se contempla la persistencia distribuida en múltiples nodos.

* Se asume que la conexión a internet y el entorno de despliegue son estables.