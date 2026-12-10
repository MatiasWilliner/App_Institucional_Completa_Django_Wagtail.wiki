## Funcionalidades para visitantes

### Navegación e información institucional

El sitio cuenta con una barra de navegación que permite acceder a las distintas secciones y contenidos. Entre ellas se encuentran las páginas generales, como Inicio y Nuestra Historia, y otras secciones específicas, como Novedades, Trabajo y Contacto.

<p align="center">
  <img width="1000" height="150" alt="barra_superior" src="https://github.com/user-attachments/assets/9f6236cb-f5f0-441d-98fc-42ee287cba21" />
</p>

<p align="center">
  <img width="500" height="800" alt="home" src="https://github.com/user-attachments/assets/a5950e23-ed1c-4a94-9323-236e2bf84d32" />
  <img width="500" height="800" alt="sobre_nosotros" src="https://github.com/user-attachments/assets/3e037dbe-7488-4e3c-8fbd-68b007e25074" />
</p>

### Consulta novedades

La sección Novedades reúne las publicaciones relacionadas con noticias y eventos de la organización. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información de cada publicación. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Noticias

Se puede consultar el listado de noticias publicadas y acceder al detalle de cada una para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada noticia a través de distintas redes sociales.

<p align="center">
  <img width="600" height="700" alt="index_page_noticias" src="https://github.com/user-attachments/assets/7558dc47-0fd7-4fa7-9d85-ddc2ab9c2df6" />
  <img width="600" height="700" alt="detalle_noticias" src="https://github.com/user-attachments/assets/d8dd9b75-93d8-4a44-94a4-93d97d9da5e1" />
</p>

#### Eventos

Se puede consultar el listado de eventos publicados y acceder a un calendario que permite visualizar las actividades programadas según sus fechas. Además, cada evento puede incluir un enlace de inscripción que permite acceder al formulario o plataforma correspondiente para registrarse.

<p align="center">
  <img width="600" height="800" alt="index_page_eventos" src="https://github.com/user-attachments/assets/d9275495-c315-45dd-8b75-68ef183a5346" />
  </p>
<p align="center">
  <img width="600" height="450" alt="calendario" src="https://github.com/user-attachments/assets/5a6e5122-d094-4c11-8ed2-cfa41c5afa63" />
</p>

### Consulta actividades de la organización

La sección Trabajo reúne los contenidos relacionados con las áreas de trabajo de la organización y los talleres que se desarrollan. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información resumida de cada elemento. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Áreas de trabajo

Se puede consultar el listado de áreas de trabajo de la organización y acceder a información sobre cada una de ellas para conocer sus objetivos y actividades.

<p align="center">
  <img width="600" height="450" alt="index_page_areas" src="https://github.com/user-attachments/assets/7cc3f502-2704-4e68-9aef-8c4ccef2ce94" />
</p>

#### Talleres

Se puede consultar el listado de talleres y acceder al detalle de cada uno para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada taller a través de distintas redes sociales y acceder a un enlace de inscripción cuando se encuentra disponible.

<p align="center">
  <img width="600" height="600" alt="index_page_talleres" src="https://github.com/user-attachments/assets/c12a63a8-801d-4b4a-9d40-0ec3273eda73" />
</p>

### Contactar con la organización

Esta sección permite consultar los datos de contacto de la organización y acceder a un formulario para enviar consultas por correo electrónico. El formulario incorpora Google reCAPTCHA como mecanismo de protección frente a envíos automatizados y mensajes no deseados (spam).

## Funcionalidades para administración

### Gestión de contenidos mediante Wagtail

Para lo que es la gestión del contenido dinámico se utiliza wagtail. Para que se tenga una relación con el estilo elegido para la organización, se personalizaron todas las secciones mas utilizadas con los colores y estilos usados en otras partes de la organización.

<p align="center">
  <img width="768" height="472" alt="admin_wagtail" src="https://github.com/user-attachments/assets/1d7ab691-be72-4750-8232-42ae55723c59" />
</p>

#### Panel de administración y secciones generales

El panel de administración de Wagtail permite acceder a las distintas herramientas y secciones destinadas a la gestión de contenidos del sitio. Además, se incorporaron personalizaciones para facilitar su utilización, incluyendo secciones específicas que funcionan como accesos directos a los distintos tipos de contenidos y permiten visualizar la cantidad de elementos cargados en cada uno.
También se realizaron modificaciones en la apariencia de algunas secciones y elementos del panel, adaptando su presentación a las necesidades del sistema.

<p align="center">
  <img width="600" height="300" alt="menu_administración_contenido_wagtail" src="https://github.com/user-attachments/assets/01b754ed-2b81-49a1-b139-370706b1803d" />
  <img width="600" height="300" alt="menu_snippets" src="https://github.com/user-attachments/assets/d4cea6ce-9ff4-4949-b43a-46f9a9cca95b" />
</p>

<p align="center">
  <img width="800" height="400" alt="menu_wagtail" src="https://github.com/user-attachments/assets/9ccfef3a-24de-4281-8b29-b9cc0f037ab0" />
</p>

<p align="center">
  <img width="600" height="300" alt="menu_wagtail_1" src="https://github.com/user-attachments/assets/bfc2a327-13fc-4274-969a-78e835c9c62c" />
  <img width="600" height="300" alt="menu_wagtail_2" src="https://github.com/user-attachments/assets/46ac1e48-0679-40ed-bf12-60dd325a7f5e" />
</p>

#### Creación de contenidos

Permite crear y cargar nuevos contenidos en las distintas secciones del sitio, como noticias, eventos, áreas de trabajo y talleres. Según el tipo de contenido, se pueden completar los campos correspondientes, incorporar imágenes y configurar la información necesaria.

<p align="center">
  <img width="650" height="300" alt="menu_administración_noticias" src="https://github.com/user-attachments/assets/78b7f8cc-13ef-473f-b93e-452e7fb02032" />
</p>

#### Edición de contenidos

Permite modificar los contenidos existentes, actualizar su información, reemplazar imágenes y realizar otros cambios necesarios para mantener actualizado el sitio.

<p align="center">
  <img width="650" height="300" alt="panel_edición_noticia" src="https://github.com/user-attachments/assets/647cd5fa-251f-4ee1-95de-07cb4eed78f9" />
</p>

#### Eliminación de contenidos

Permite eliminar contenidos que ya no se necesitan o que dejaron de estar vigentes, como noticias, eventos, áreas de trabajo y talleres.

### Administración de usuarios y elementos internos

Esta sección permite acceder a las herramientas destinadas a la administración de usuarios y permisos del sistema mediante el panel de administración de Django.

<p align="center">
  <img width="600" height="400" alt="admin_django" src="https://github.com/user-attachments/assets/470e0edb-d089-4cd3-81ad-5e3a1097d45c" />
</p>

#### Panel de administración y secciones generales

El panel proporciona acceso a las distintas secciones de gestión interna. Se realizaron ajustes en su configuración y apariencia con el objetivo de simplificar la interfaz y facilitar el acceso a las opciones disponibles.

#### Gestión de usuarios

La creación, modificación y eliminación de usuarios se realiza utilizando las funcionalidades proporcionadas por Django Admin. Además, se dispone de opciones para administrar los permisos y roles de los usuarios.

<p align="center">
  <img width="650" height="400" alt="menu_admin_django" src="https://github.com/user-attachments/assets/fbaba316-2a59-406a-9e31-7b4865e26d99" />
</p>