# Proyectos con Raspberry
## Tu nube y web privadas

Para facilitar el seguimiento del libro, todos los archivos de configuración, los guiones y comandos que aparecen a lo largo de las distintas etapas están disponibles en este repositorio público.

### Cómo están hechos

Los archivos están organizados por temas en el mismo orden que en el libro. El lector puede consultarlos, copiarlos y pegarlos en su propio equipo, de modo que no tenga que teclear cada línea a mano ni preguntarse si una diferencia se debe a un error propio o a una variante del texto. 

Un archivo por apartado de nivel 2 donde se teclea: del 3.2 al 3.8 y del 4.1 al 4.8. Ni el 3.1 (solo hardware) ni la etapa conceptual tienen archivo, porque no hay nada que reproducir.

Se han excluido las salidas de ejemplo, los esquemas y las direcciones que solo se abren en el navegador. Así lo copiado y pegado es siempre algo que se ejecuta o que se guarda.
Una decisión que he tomado

El contenido de archivos como compose.yaml, .env, Caddyfile o smb.conf van cada uno precedido de una línea en negrita con su ruta, por ejemplo Archivo ~/docker/infra/compose.yaml. Los de SQL llevan la indicación «En phpMyAdmin → pestaña SQL».

Cosas que se han añadido para que el copiar y pegar funcione
La lista de módulos de Drupal del Anexo A del libro va dentro del documento 4.2, con su nano, en el punto donde hace falta.
Los comandos de la tabla de actualizaciones de 4.8.3, convertidos en un bloque con un cd por servicio.
Algunos comandos que en el libro solo aparecían dentro del texto: cat de la clave de TFA, sudo shutdown -h now antes de la imagen de la SD, la edición de config.php de Moodle, docker stats y dpkg --configure -a.
Un cd en un punto de Drupal donde, siguiendo el libro paso a paso, el lector estaría en otra carpeta y el comando fallaría.

### Lo que debes revisar

Orden de pegado: están en el orden del libro. Quien los copie seguidos debe tener en cuenta que algunos comandos se ejecutan en la carpeta fijada por un cd anterior.
Valores de ejemplo: siguen siendo los del libro (usuario, 192.168.1.50, midominio.duckdns.org, CONTRASEÑA...). El lector tendrá que sustituirlos, como en el libro.

Los archivos están pensados como complemento del libro, no como sustituto: el texto explica el porqué de cada decisión y el orden en que conviene tomarla, mientras que los archivos reúnen el código final listo para usar.
