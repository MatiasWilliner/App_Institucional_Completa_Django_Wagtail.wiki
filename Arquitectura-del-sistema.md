## Arquitectura general

La aplicación sigue una arquitectura monolítica modular, en la que los distintos componentes y funcionalidades se encuentran integrados dentro de un mismo proyecto Django.
 
El sistema se organiza en aplicaciones independientes a nivel funcional, cada una con responsabilidades específicas. Sin embargo, todas comparten la estructura y configuración general del proyecto, formando parte de una única aplicación. Esta organización permite mantener una separación de responsabilidades entre los distintos módulos, facilitando el mantenimiento y la evolución del sistema sin necesidad de implementar servicios independientes.

<p align=center>
  <img width="800" height="500" alt="Arquitectura monolítica modular en Django" src="https://github.com/user-attachments/assets/e2e77191-b052-43c7-bf8b-695ce5af4157" />
</p>

## Organización del proyecto

El proyecto se encuentra organizado en directorios que permiten separar las aplicaciones, los archivos de configuración y los recursos utilizados por la aplicación. La estructura general se puede dividir en las siguientes partes:

- Carpeta de aplicación: cada aplicación Django del proyecto cuenta con su propio directorio, que contiene los archivos y componentes correspondientes a su funcionamiento. Las aplicaciones son: app_contacto, app_general, app_novedades y app_trabajo.
- Carpeta del proyecto: contiene los archivos de configuración principales de Django, incluyendo la configuración general, las rutas y los demás componentes necesarios para la ejecución de la aplicación.
- Media: directorio destinado al almacenamiento de archivos multimedia cargados desde el sistema, como imágenes.
- Templates: contiene las plantillas generales utilizadas por el proyecto, incluyendo el archivo robots.txt.
- Archivos de configuración y gestión: incluye archivos como manage.py, requirements.txt, pytest.ini y .gitignore, utilizados para la administración del proyecto, la gestión de dependencias, la configuración de pruebas y el control de versiones.

<p align=center>
  <img width="285" height="316" alt="organización de la aplicación" src="https://github.com/user-attachments/assets/64e6829a-9cb5-4f7f-8cc4-306cbabd470e" />
</p>

## Aplicaciones Django

El proyecto se encuentra dividido en cuatro aplicaciones Django, cada una encargada de agrupar las funcionalidades relacionadas con una determinada área del sitio. Esta organización permite separar responsabilidades y mantener una estructura modular. Cada aplicación cuenta además con sus correspondientes pruebas automatizadas, destinadas a verificar el correcto funcionamiento de sus funcionalidades.

- App general: Contiene las páginas generales del sitio institucional, como la página de inicio, nuestra historia y otras páginas de contenido general.
- App novedades: Agrupa los modelos, vistas y plantillas relacionados con la gestión y visualización de noticias y eventos.
- App Trabajo: Contiene los componentes relacionados con las áreas de trabajo y los talleres, incluyendo sus respectivos modelos, vistas y plantillas.
- App Contacto: Implementa el formulario de contacto y el envío de correos electrónicos.

## Integración de Django con Wagtail

El proyecto utiliza Django como framework principal para el desarrollo de la aplicación web y Wagtail como sistema de gestión de contenidos (CMS), integrado sobre Django. La implementación combina vistas convencionales de Django con modelos de páginas proporcionados por Wagtail, según las características y necesidades de cada sección de la aplicación.

- Vistas de Django: se utilizan para implementar páginas y funcionalidades que no requieren la estructura de gestión de contenidos de Wagtail, como la página de inicio, el formulario de contacto y la sección nuestra historia.
- Modelos de páginas de Wagtail: se utilizan para implementar secciones cuyo contenido requiere ser administrado desde el CMS, como noticias, eventos, áreas de trabajo y talleres. Para ello, se utilizan modelos basados en Page y páginas de índice (IndexPage), que permiten organizar y gestionar los distintos tipos de contenido.

La administración de los contenidos implementados mediante Wagtail se realiza desde su propio panel de administración, mientras que Django proporciona la estructura general de la aplicación, el manejo de rutas, las vistas y la lógica de negocio. Además, se utiliza el panel de administración nativo de Django para la gestión de usuarios y otros elementos internos del sistema. 

De esta manera, ambas tecnologías se complementan, permitiendo combinar funcionalidades desarrolladas directamente con Django y herramientas de gestión de contenidos proporcionadas por Wagtail.