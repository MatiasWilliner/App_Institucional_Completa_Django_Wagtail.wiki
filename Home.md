# Ejemplo de una aplicación web institucional con Wagtail

## Descripción y objetivos del proyecto

Aplicación web institucional desarrollada con Django, utilizando Wagtail como sistema de gestión de contenidos (CMS). El proyecto tiene como objetivo proporcionar un sitio web que permita publicar y administrar información institucional, noticias, eventos y actividades, además de ofrecer canales de comunicación con los usuarios.

La aplicación se encuentra estructurada en cuatro aplicaciones internas de Django, cada una orientada a un conjunto específico de funcionalidades:

- Novedades: contiene las funcionalidades, vistas y plantillas relacionadas con la publicación y visualización de noticias y eventos.
- Trabajo: reúne las funcionalidades, vistas y plantillas correspondientes a las áreas de trabajo y los talleres.
- Contacto: implementa el formulario de contacto y el envío de correos electrónicos, junto con las plantillas necesarias para su visualización y utilización.
- General: contiene las funcionalidades, vistas y plantillas correspondientes a las páginas generales del sitio, como la página de inicio, la sección Nuestra Historia y otras páginas de contenido institucional.

La gestión del contenido editable del sitio se realiza mediante Wagtail, que proporciona un panel de administración y herramientas para crear, modificar, organizar y publicar contenidos. Por otra parte, el panel de administración de Django se utiliza para la gestión de usuarios y otros elementos propios de la administración interna de la aplicación.

## Tecnologías ustilizadas:

### Base de datos
- Mysql

### Backend
- Python
- Django

### CMS
- Wagtail

### Frontend
- CSS
- Bootstrap
- HTML

### Testing
- Pytest
- Unittest

