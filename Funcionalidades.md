## Funcionalidades para visitantes

### Navegación e información institucional

El sitio cuenta con una barra de navegación que permite acceder a las distintas secciones y contenidos. Entre ellas se encuentran las páginas generales, como Inicio y Nuestra Historia, y otras secciones específicas, como Novedades, Trabajo y Contacto.

### Consulta novedades

La sección Novedades reúne las publicaciones relacionadas con noticias y eventos de la organización. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información de cada publicación. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Noticias

Se puede consultar el listado de noticias publicadas y acceder al detalle de cada una para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada noticia a través de distintas redes sociales.

#### Eventos

Se puede consultar el listado de eventos publicados y acceder a un calendario que permite visualizar las actividades programadas según sus fechas. Además, cada evento puede incluir un enlace de inscripción que permite acceder al formulario o plataforma correspondiente para registrarse.

### Consulta actividades de la organización

La sección Trabajo reúne los contenidos relacionados con las áreas de trabajo de la organización y los talleres que se desarrollan. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información resumida de cada elemento. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Áreas de trabajo

Se puede consultar el listado de áreas de trabajo de la organización y acceder a información sobre cada una de ellas para conocer sus objetivos y actividades.

#### Talleres

Se puede consultar el listado de talleres y acceder al detalle de cada uno para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada taller a través de distintas redes sociales y acceder a un enlace de inscripción cuando se encuentra disponible.

### Contactar con la organización

Esta sección permite consultar los datos de contacto de la organización y acceder a un formulario para enviar consultas por correo electrónico. El formulario incorpora Google reCAPTCHA como mecanismo de protección frente a envíos automatizados y mensajes no deseados (spam).

## Funcionalidades para administración

### Gestión de contenidos mediante Wagtail

Para lo que es la gestión del contenido dinámico se utiliza wagtail. Para que se tenga una relación con el estilo elegido para la organización, se personalizaron todas las secciones mas utilizadas con los colores y estilos usados en otras partes de la organización.

#### Panel de administración y secciones generales

El panel de administración de Wagtail permite acceder a las distintas herramientas y secciones destinadas a la gestión de contenidos del sitio. Además, se incorporaron personalizaciones para facilitar su utilización, incluyendo secciones específicas que funcionan como accesos directos a los distintos tipos de contenidos y permiten visualizar la cantidad de elementos cargados en cada uno.
También se realizaron modificaciones en la apariencia de algunas secciones y elementos del panel, adaptando su presentación a las necesidades del sistema.

#### Creación de contenidos

Permite crear y cargar nuevos contenidos en las distintas secciones del sitio, como noticias, eventos, áreas de trabajo y talleres. Según el tipo de contenido, se pueden completar los campos correspondientes, incorporar imágenes y configurar la información necesaria.

#### Edición de contenidos

Permite modificar los contenidos existentes, actualizar su información, reemplazar imágenes y realizar otros cambios necesarios para mantener actualizado el sitio.

#### Eliminación de contenidos

Permite eliminar contenidos que ya no se necesitan o que dejaron de estar vigentes, como noticias, eventos, áreas de trabajo y talleres.

### Administración de usuarios y elementos internos

Esta sección permite acceder a las herramientas destinadas a la administración de usuarios y permisos del sistema mediante el panel de administración de Django.

#### Panel de administración y secciones generales

El panel proporciona acceso a las distintas secciones de gestión interna. Se realizaron ajustes en su configuración y apariencia con el objetivo de simplificar la interfaz y facilitar el acceso a las opciones disponibles.

#### Gestión de usuarios

La creación, modificación y eliminación de usuarios se realiza utilizando las funcionalidades proporcionadas por Django Admin. Además, se dispone de opciones para administrar los permisos y roles de los usuarios.