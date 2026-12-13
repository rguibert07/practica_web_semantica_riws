## Preparación del entorno

1. Datos:
   - `sparqlIn11Minutes.ttl` (ejercicios 1 a 3): ya descargado.
   - `ex012.ttl` (ejercicio 4): descargar de https://www.learningsparql.com/2ndeditionexamples/

2. Motor SPARQL: Jena ARQ (incluido en Apache Jena). En clase se usa `apache-jena-6.3.0`, que necesita Java 21 JRE.

3. Configuración portable (sin instalación, no interfiere con otras versiones del equipo):
   - Crear la carpeta de trabajo `JENA_JAVA` en una ruta sin espacios (por ejemplo `C:\JENA_JAVA` en Windows o `/opt/JENA_JAVA` en Linux/macOS).
   - Descargar la versión portable de Java 21 JRE de Adoptium (https://adoptium.net/temurin/releases/?version=21) y extraerla dentro de `JENA_JAVA`, por ejemplo en la carpeta `jdk-21`.
   - Descargar Apache Jena 6.3.0 (https://jena.apache.org/download/index.cgi): `apache-jena-6.3.0.zip` para Windows o `apache-jena-6.3.0.tar.gz` para Linux/macOS. Extraerlo dentro de `JENA_JAVA`, por ejemplo en la carpeta `apache-jena-6.3.0`.

4. Guardar el script de inicialización en la carpeta `JENA_JAVA`:
   - Windows: `init-jena.bat`
   - Linux/macOS: `init-jena.sh`, que se ejecuta con `source ./init-jena.sh` para que las variables exportadas persistan en la sesión actual.
   - El contenido de ambos scripts está en las diapositivas de clase (Configuración de Apache Jena). Hay que ajustar `JAVA_FOLDER` y `JENA_FOLDER` a los nombres de las carpetas extraídas.

5. La configuración es portable y temporal: hay que ejecutar el script en cada sesión de trabajo.

6. Comprobación:
   `sparql --version`

7. Ejecución de las consultas:
   `sparql --data [ficheroDatos] --query [ficheroConsulta]`
   Ejemplo: `sparql --data sparqlIn11Minutes.ttl --query q1.rq`

## Pasos para completar la práctica

1. Rellenar en `PrWS.md` los datos de los dos integrantes del grupo, sin eliminar los comentarios delimitadores.

2. Escribir todas las respuestas **exclusivamente** entre los delimitadores `<!-- INICIO RESPUESTA -->` y `<!-- FIN RESPUESTA -->`. No modificar los títulos ni los enunciados.

3. Incluir cada consulta en un bloque de código `sparql`. Los datos del Ejercicio 8 van en bloques `turtle` y `json`, para permitir su copia y ejecución directa.

4. Realizar los ejercicios:
   - **Ejercicio 1:** con Jena ARQ sobre `sparqlIn11Minutes.ttl`, obtener nombre, apellidos y cargo de los empleados que **no realizaron** el curso de orientación.
   - **Ejercicio 2:** con Jena ARQ sobre `sparqlIn11Minutes.ttl`, obtener `"Apellido, Nombre"` en una única columna, cargo y fecha del curso de orientación, de los empleados que lo realizaron con posterioridad al 1 de marzo de 2015. Añadir una breve nota sobre el tipo de dato de la fecha.
   - **Ejercicio 3:** con Jena ARQ sobre `sparqlIn11Minutes.ttl` y los operadores vistos en clase, plantear una consulta de interés propia (enunciado y código).
   - **Ejercicio 4:** con Jena ARQ sobre `ex012.ttl`, obtener nombre y dirección de correo de los contactos con dirección de Gmail.
   - **Ejercicio 5:** sobre DBpedia (https://dbpedia.org/sparql), obtener URI, nombre completo (etiqueta filtrada por idioma) y fecha de nacimiento de 10 tenistas, ordenados por fecha de nacimiento.
   - **Ejercicio 6:** sobre DBpedia, plantear una consulta sobre un tema de interés (enunciado y código). Se valora el uso de `rdfs:label` con filtrado de idioma, el correcto manejo de tipos de datos, el formato de salida y la complejidad (filtros, `OPTIONAL`, agregaciones o modificadores).
   - **Ejercicio 7:** buscar y analizar dos conjuntos de datos RDF distintos de DBpedia. Para cada uno, describir su utilidad o propósito, clases o propiedades principales y endpoint SPARQL (con cualquier configuración necesaria), y plantear una consulta de interés (enunciado y código) con la captura de su ejecución.
   - **Ejercicio 8:** sobre un dominio de interés, generar manualmente un conjunto de datos en Turtle reutilizando Schema.org, con múltiples entidades relacionadas, tipos de datos `xsd:` explícitos y al menos un enlace externo `schema:sameAs` a Wikidata o DBpedia. Validar con `riot --validate` y convertir a JSON-LD con `riot --output=JSONLD`. Plantear una consulta SPARQL de interés sobre el grafo y ejecutarla con Jena ARQ. Usar el namespace `https://schema.org/` de forma coherente en el archivo `.ttl` y en el `PREFIX` de la consulta.

5. Guardar las capturas de pantalla en `img/` en formato `.png`, respetando los nombres indicados en `PrWS.md`. Como evidencia de ejecución real:
   - En ejecuciones locales (Jena ARQ / RIOT), la captura debe mostrar el **prompt completo del terminal** (usuario y directorio de trabajo), el comando ejecutado y la salida obtenida.
   - En ejecuciones web (endpoints SPARQL), la captura debe incluir la **barra de direcciones del navegador**, la consulta y los resultados.