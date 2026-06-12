# Festival DevOps Music Fest - Control de Versiones

Este repositorio contiene la estructura completa y el control de versiones para el despliegue del proyecto Festival DevOps Music Fest, abarcando la integración de servicios frontend y backend mediante herramientas de contenedorización y flujos de trabajo profesionales.

**Tecnologías Utilizadas**

* **Frontend:** Desarrollado con HTML5 y CSS3 para estructurar y dar estilos a la Landing Page principal del festival.
* **Backend:** Implementado con el microframework Flask de Python para la gestión de la API y peticiones del sistema.
* **Docker:** Utilizado para la creación de entornos aislados mediante Dockerfiles específicos tanto en el desarrollo del servidor como en el empaquetamiento del entorno.
* **Docker Compose:** Empleado para la orquestación de múltiples contenedores, configurando de manera centralizada las redes de comunicación y los volúmenes para la persistencia de datos.
* **Git:** Herramienta local utilizada para el control de versiones, permitiendo el aislamiento de características mediante ramas independientes (features) y su posterior integración limpia.
* **GitHub:** Plataforma remota empleada para el almacenamiento seguro del código fuente, el seguimiento de los commits y la colaboración del proyecto.

**Instrucciones de Uso**

Para levantar el entorno completo de la aplicación utilizando Docker Compose, ejecute el siguiente comando en la raíz del proyecto:

docker compose up -d