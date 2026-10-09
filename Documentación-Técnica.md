# Documentación

## Tipos de usuarios

En la aplicación se identifican dos tipos principales de usuarios: visitantes y administradores. Los visitantes pueden acceder e interactuar con las funcionalidades disponibles en el sitio público, mientras que los administradores cuentan con permisos para gestionar el contenido de la aplicación.

La administración de usuarios y permisos se basa en las funcionalidades que ofrecen Django para la gestión de usuarios y Wagtail para la administración de contenido. Django distingue entre usuarios regulares, que no tienen acceso al sitio de administración (non-staff); usuarios con dicho acceso (staff); y superusuarios (superusers), que disponen de todos los permisos.

Wagtail utiliza el mismo sistema de usuarios de Django y lo complementa con grupos y permisos específicos para la gestión de contenido. Entre los roles habituales se encuentran los editores y moderadores, cuyas autorizaciones determinan qué acciones pueden realizar sobre el contenido, como crearlo, modificarlo, revisarlo o publicarlo. 

El superusuario de Django cuenta con acceso completo al panel de administración de Wagtail, equivalente al del usuario administrador de esta plataforma. Esto le permite gestionar tanto el contenido como las configuraciones y demás funcionalidades administrativas disponibles en Wagtail.

## Casos de uso

A continuación, se presenta el diagrama de casos de uso, en el que se detallan los diferentes casos de uso identificados para la aplicación.

<p align="center">
 <img width="841" height="527" alt="Diagrama de casos de uso" src="https://github.com/user-attachments/assets/64e648d2-115b-4ab7-8c3b-c6735629233b" />
</p>

## Modelo de datos

A continuación, se presenta el modelo de datos de la aplicación, que comprende exclusivamente las tablas correspondientes a los modelos definidos específicamente para el proyecto, excluyendo las tablas propias de Django y Wagtail.

<p align="center">
 <img width="592" height="801" alt="Modelo de datos" src="https://github.com/user-attachments/assets/0bc0c560-2cf7-4c28-954c-1f19525dd3d4" />
</p>

