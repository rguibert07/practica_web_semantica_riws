# Práctica Web Semántica

- **Universidad:** Universidade da Coruña — Facultad de Informática
- **Titulación:** Máster Universitario en Ingeniería Informática (MUEI)
- **Asignatura:** Recuperación de Información y Web Semántica (RIWS)
- **Curso:** 2026/2027
- **Convocatoria:** Enero (1ª Edición Ordinaria)
- **Fecha límite de entrega:**  23:59 del lunes 28 de diciembre de 2026.
- **Versión:** v1, 2026-12-11.

## Identificación del grupo

Esta práctica se realiza en grupos de **2 personas**. Rellenad vuestros datos sin eliminar los comentarios delimitadores:

- **Alumno 1 (LLilart, Rosana):** <!-- INICIO RESPUESTA --> <!-- FIN RESPUESTA -->
- **Alumno 2 (Sanchez, Miryam Raquel):** <!-- INICIO RESPUESTA --> <!-- FIN RESPUESTA -->

---

## Instrucciones de formato y entrega
<!-- PRIV_JVN: revisar el nombre del .zip -->
1. **Estructura de la entrega:** Uno solo de los integrantes del grupo subirá al Campus Virtual un único archivo `.zip` nombrado sin espacios ni tildes con el formato `<Alumno1_Apellido1>_y_<Alumno2_Apellido1>_PrWS.zip` (ej. `Smith_y_Perez_PrWS.zip`) con la siguiente estructura:
   ```text
   Alumno1_Apellido1>_y_<Alumno2_Apellido1>_PrWS.zip
   ├── PrWS.md
   └── img/
       ├── ej01_resultado.png
       ├── ej02.01_resultado.png
       ├── ej02.02_resultado.png
       └── ...
   ```
2. **Edición del documento:** Escribid todas vuestras respuestas **exclusivamente** entre los delimitadores `<!-- INICIO RESPUESTA -->` y `<!-- FIN RESPUESTA -->`. No modifiquéis los títulos ni los enunciados.
3. **Código reproducible:** Incluid cada consulta en un bloque de código ```` ```sparql ```` (y los datos del Ejercicio 8 en bloques ```` ```turtle ```` y ```` ```json ````) para permitir su copia y ejecución directa.
4. **Capturas de pantalla obligatorias:** Todas las capturas deben guardarse en `img/` en formato `.png` respetando los nombres indicados. Como evidencia de ejecución real:
   - En ejecuciones locales (**Jena ARQ / RIOT**), la captura debe mostrar el **prompt completo del terminal** (usuario/directorio de trabajo), el comando ejecutado y la salida obtenida.
   - En ejecuciones web (**endpoints SPARQL**), la captura debe incluir la **barra de direcciones del navegador**, la consulta y los resultados.

---

## Recursos

- **Datasets `sparqlIn11Minutes.zip` y `ex012.ttl`:** [https://www.learningsparql.com/2ndeditionexamples/](https://www.learningsparql.com/2ndeditionexamples/)
- **DBpedia SPARQL Endpoint:** [https://dbpedia.org/sparql](https://dbpedia.org/sparql)
- **Endpoints públicos recomendados (Ej. 7):**
  - Wikidata Query Service: [https://query.wikidata.org/](https://query.wikidata.org/)
  - Datos Abiertos España (datos.gob.es): [https://datos.gob.es/sparql](https://datos.gob.es/sparql) (guía y ejemplos: [https://datos.gob.es/ejemplos-sparql](https://datos.gob.es/ejemplos-sparql))
- **Vocabulario Schema.org (Ej. 8):**
  - Jerarquía completa: [https://schema.org/docs/full.html](https://schema.org/docs/full.html)
  - Validador online (JSON-LD): [https://validator.schema.org/](https://validator.schema.org/)

---

## Ejercicio 1

> Utilizando **Jena ARQ** sobre el archivo `sparqlIn11Minutes.ttl`, plantead una consulta para obtener: **nombre, apellidos y cargo** en la empresa de todos los empleados que **no realizaron** el curso de orientación.
<!-- INICIO RESPUESTA -->
```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT ?givenName ?familyName ?title
WHERE
{
   ?person vcard:given-name ?givenName .
   ?person vcard:family-name ?familyName .
   ?person vcard:title ?title .
   FILTER NOT EXISTS { ?person sn:completedOrientation ?oDate . }
}
```

![Resultado Ejercicio 1](img/ej01_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 2

> Utilizando **Jena ARQ** sobre `sparqlIn11Minutes.ttl`, plantead una consulta para obtener: **`"Apellido, Nombre"`** (en ese formato y en una única columna), **cargo** en la empresa y **fecha** del curso de orientación, para todos los empleados que hayan realizado dicho curso **con posterioridad al 1 de marzo de 2015**.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT ?nombreCompleto ?title ?oDate
WHERE
{
   ?person vcard:given-name ?givenName .
   ?person vcard:family-name ?familyName .
   ?person vcard:title ?title .
   ?person sn:completedOrientation ?oDate .
   BIND(CONCAT(?familyName, ", ", ?givenName) AS ?nombreCompleto)
   FILTER(?oDate > "2015-03-01")
}
```

**Breve nota sobre el tipo de dato de la fecha:**
La fecha es un literal de tipo xsd:string (no xsd:date). El FILTER compara cadenas, y funciona porque el formato ISO AAAA-MM-DD ordena igual alfabéticamente que cronológicamente.Se ha comprobado con la función DATATYPE() que las tres fechas son de tipo http://www.w3.org/2001/XMLSchema#string.

![Resultado Ejercicio 2](img/ej02_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 3

> Utilizando **Jena ARQ** sobre `sparqlIn11Minutes.ttl` y los operadores vistos en clase, plantead (**enunciado y código**) una consulta de interés propia.

<!-- INICIO RESPUESTA -->
**Enunciado propuesto:**
Obtener el nombre completo (en formato "Nombre Apellido"), el cargo y la fecha de contratación de los empleados contratados antes del 1 de marzo de 2015, mostrando además la fecha de su curso de orientación si la tienen. Los empleados que no hayan hecho el curso deben aparecer igualmente, con esa columna vacía.

```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT ?nombreCompleto ?title ?hireDate ?oDate
WHERE
{
   ?person vcard:given-name ?givenName .
   ?person vcard:family-name ?familyName .
   ?person vcard:title ?title .
   ?person sn:hireDate ?hireDate .
   OPTIONAL { ?person sn:completedOrientation ?oDate . }
   BIND(CONCAT(?givenName, " ", ?familyName) AS ?nombreCompleto)
   FILTER(?hireDate < "2015-03-01")
}
```

![Resultado Ejercicio 3](img/ej03_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 4

> Utilizando **Jena ARQ** sobre el archivo `ex012.ttl`, plantead una consulta para obtener **nombre y dirección de correo** de todos los contactos que tengan una dirección de correo de **Gmail**.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX ab: <http://learningsparql.com/ns/addressbook#>

SELECT ?firstName ?lastName ?email
WHERE
{
   ?person ab:firstName ?firstName .
   ?person ab:lastName ?lastName .
   ?person ab:email ?email .
   FILTER(STRENDS(?email, "@gmail.com"))
}
```

![Resultado Ejercicio 4](img/ej04_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 5

> Sobre **DBpedia** (`[https://dbpedia.org/sparql](https://dbpedia.org/sparql)`), plantead una consulta para obtener la **URI, el nombre completo** (etiqueta legible filtrada por idioma) y la **fecha de nacimiento** de **10 tenistas**, ordenados por fecha de nacimiento.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?tenista (STR(?etiqueta) AS ?nombre) ?fechaNacimiento
WHERE {
    ?tenista a dbo:TennisPlayer .
    ?tenista rdfs:label ?etiqueta .
    ?tenista dbo:birthDate ?fechaNacimiento .

    FILTER(LANG(?etiqueta) = "en")
    FILTER(DATATYPE(?fechaNacimiento) = xsd:date)

    FILTER NOT EXISTS {
        ?tenista a dbo:Monument .
    }
}
ORDER BY DESC(?fechaNacimiento)
LIMIT 10
```

![Resultado Ejercicio 5](img/ej05_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 6

> Sobre **DBpedia**, plantead (**enunciado y código**) una consulta sobre un tema de vuestro interés. Se valorará el uso de `rdfs:label` con filtrado de idioma, el correcto manejo de tipos de datos, el formato de salida y la complejidad de la consulta (filtros, `OPTIONAL`, agregaciones o modificadores).

<!-- INICIO RESPUESTA -->
**Enunciado propuesto:**
Obtener el nombre, la población y la capital de los países registrados en DBpedia cuya población sea superior a 10 millones de habitantes. Mostrar el nombre en inglés y la capital cuando esté disponible. Ordenar los resultados de mayor a menor población y limitar la salida a 10 países.

```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?pais ?nombre ?poblacion ?capital

WHERE {

    ?pais a dbo:Country .

    ?pais rdfs:label ?etiqueta .

    FILTER(LANG(?etiqueta) = "en")

    BIND(STR(?etiqueta) AS ?nombre)

    ?pais dbo:populationTotal ?poblacion .

    FILTER(
        isNumeric(?poblacion) &&
        ?poblacion > 10000000
    )

    OPTIONAL {
        ?pais dbo:capital ?capital .
    }
}

ORDER BY DESC(?poblacion)

LIMIT 10
```

![Resultado Ejercicio 6](img/ej06_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 7

> Buscad y analizad **dos conjuntos de datos RDF** disponibles en Internet distintos de DBpedia (por ejemplo, Wikidata, datos.gob.es u otros datasets activos del LOD Cloud). Para cada conjunto de datos:
> 1. Describid su utilidad/propósito, clases o propiedades principales y dirección del endpoint SPARQL (junto con cualquier configuración necesaria).
> 2. Plantead (**enunciado y código**) una consulta de interés y adjuntad la captura de su ejecución.

### 7.1. Dataset 1

<!-- INICIO RESPUESTA -->
- **Nombre y propósito:**
- **Endpoint SPARQL:**
- **Vocabularios / campos principales:**
- **Enunciado de la consulta:**

```sparql
# Escribid aquí la consulta SPARQL
```

![Resultado Ejercicio 7.1](img/ej07_dataset1.png)
<!-- FIN RESPUESTA -->

### 7.2. Dataset 2

<!-- INICIO RESPUESTA -->
- **Nombre y propósito:**
- **Endpoint SPARQL:**
- **Vocabularios / campos principales:**
- **Enunciado de la consulta:**

```sparql
# Escribid aquí la consulta SPARQL
```

![Resultado Ejercicio 7.2](img/ej07_dataset2.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 8

> Sobre un dominio de vuestro interés (películas, videojuegos, libros, productos, eventos, cursos, etc.):
> 1. Generad manualmente un conjunto de datos en formato **Turtle** reutilizando **Schema.org** (`@prefix schema: [https://schema.org/](https://schema.org/) .`), complementado opcionalmente con otros vocabularios (`dcterms:`, `foaf:`, etc.). Incluid múltiples entidades relacionadas entre sí, tipos de datos `xsd:` explícitos (fechas, números) y, al menos, un enlace externo (`schema:sameAs`) a Wikidata o DBpedia.
> 2. Validad la sintaxis del archivo con **`riot --validate`** (Apache Jena) y convertidlo a **JSON-LD** mediante **`riot --output=JSONLD`** (podéis comprobar opcionalmente la estructura resultante en [https://validator.schema.org/](https://validator.schema.org/)). Adjuntad la captura de los comandos en terminal y el JSON-LD generado.
> 3. Plantead (**enunciado y código**) una consulta SPARQL de interés sobre vuestro grafo (usando cláusulas vistas en clase como `FILTER`, `OPTIONAL`, `ORDER BY` o agregaciones), ejecutadla con **Jena ARQ** y adjuntad la captura del resultado.
>
> *Nota:* Sed coherentes con el namespace de Schema.org (`[https://schema.org/](https://schema.org/)`) tanto en vuestro archivo `.ttl` como en el `PREFIX` de la consulta SPARQL.

<!-- INICIO RESPUESTA -->
**Descripción del dominio y tipos/propiedades de Schema.org utilizados:**
El conjunto de datos modela un dominio cinematográfico reutilizando el vocabulario Schema.org, complementado con tipos de datos explícitos de XML Schema (xsd:) y un enlace externo a Wikidata.
Tipos: schema:Movie, schema:Person, schema:Organization y schema:AggregateRating (nodo vacío).
Propiedades: schema:name, schema:datePublished, schema:duration, schema:genre, schema:director, schema:actor, schema:productionCompany, schema:birthDate, schema:aggregateRating, schema:ratingValue, schema:ratingCount y schema:sameAs.
Tipos de datos: xsd:date, xsd:duration, xsd:decimal y xsd:integer.
```turtle
@prefix schema: <https://schema.org/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ex: <http://example.org/cine/> .

ex:HiddenFigures a schema:Movie ;
    schema:name "Figuras ocultas"@es , "Hidden Figures"@en ;
    schema:datePublished "2016-12-25"^^xsd:date ;
    schema:duration "PT2H7M"^^xsd:duration ;
    schema:genre "Drama" ;
    schema:director ex:TheodoreMelfi ;
    schema:actor ex:TarajiPHenson , ex:OctaviaSpencer , ex:MahershalaAli ;
    schema:productionCompany ex:CherninEntertainment , ex:Fox2000Pictures ;
    schema:aggregateRating _:rating ;
    schema:sameAs <https://www.wikidata.org/entity/Q23755544> .

_:rating a schema:AggregateRating ;
    schema:ratingValue "7.8"^^xsd:decimal ;
    schema:ratingCount "260000"^^xsd:integer .

ex:TheHelp a schema:Movie ;
    schema:name "Criadas y señoras"@es , "The Help"@en ;
    schema:datePublished "2011-08-10"^^xsd:date ;
    schema:duration "PT2H26M"^^xsd:duration ;
    schema:genre "Drama" ;
    schema:director ex:TateTaylor ;
    schema:actor ex:ViolaDavis , ex:EmmaStone , ex:OctaviaSpencer ;
    schema:productionCompany ex:DreamWorksPictures , ex:ParticipantMedia .

ex:GreenBook a schema:Movie ;
    schema:name "Green Book"@es , "Green Book"@en ;
    schema:datePublished "2018-11-16"^^xsd:date ;
    schema:duration "PT2H10M"^^xsd:duration ;
    schema:genre "Drama" ;
    schema:director ex:PeterFarrelly ;
    schema:actor ex:ViggoMortensen , ex:MahershalaAli ;
    schema:productionCompany ex:ParticipantMedia , ex:DreamWorksPictures .

ex:TheodoreMelfi a schema:Person ; schema:name "Theodore Melfi" .
ex:TateTaylor a schema:Person ;
    schema:name "Tate Taylor" ;
    schema:birthDate "1969-06-03"^^xsd:date .
ex:PeterFarrelly a schema:Person ; schema:name "Peter Farrelly" .
ex:TarajiPHenson a schema:Person ; schema:name "Taraji P. Henson" .
ex:OctaviaSpencer a schema:Person ; schema:name "Octavia Spencer" .
ex:MahershalaAli a schema:Person ; schema:name "Mahershala Ali" .
ex:ViolaDavis a schema:Person ; schema:name "Viola Davis" .
ex:EmmaStone a schema:Person ; schema:name "Emma Stone" .
ex:ViggoMortensen a schema:Person ; schema:name "Viggo Mortensen" .

ex:CherninEntertainment a schema:Organization ; schema:name "Chernin Entertainment" .
ex:Fox2000Pictures a schema:Organization ; schema:name "Fox 2000 Pictures" .
ex:DreamWorksPictures a schema:Organization ; schema:name "DreamWorks Pictures" .
ex:ParticipantMedia a schema:Organization ; schema:name "Participant Media" .
```

**Salida en JSON-LD generada con `riot --output=JSONLD`:**

```json
{
    "@graph": [
        {
            "@id": "ex:ParticipantMedia",
            "schema:name": "Participant Media",
            "@type": "schema:Organization"
        },
        {
            "@id": "ex:DreamWorksPictures",
            "schema:name": "DreamWorks Pictures",
            "@type": "schema:Organization"
        },
        {
            "@id": "ex:Fox2000Pictures",
            "schema:name": "Fox 2000 Pictures",
            "@type": "schema:Organization"
        },
        {
            "@id": "ex:CherninEntertainment",
            "schema:name": "Chernin Entertainment",
            "@type": "schema:Organization"
        },
        {
            "@id": "ex:ViggoMortensen",
            "schema:name": "Viggo Mortensen",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:EmmaStone",
            "schema:name": "Emma Stone",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:ViolaDavis",
            "schema:name": "Viola Davis",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:MahershalaAli",
            "schema:name": "Mahershala Ali",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:OctaviaSpencer",
            "schema:name": "Octavia Spencer",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:TarajiPHenson",
            "schema:name": "Taraji P. Henson",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:PeterFarrelly",
            "schema:name": "Peter Farrelly",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:TateTaylor",
            "schema:birthDate": {
                "@value": "1969-06-03",
                "@type": "xsd:date"
            },
            "schema:name": "Tate Taylor",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:TheodoreMelfi",
            "schema:name": "Theodore Melfi",
            "@type": "schema:Person"
        },
        {
            "@id": "ex:GreenBook",
            "schema:productionCompany": [
                {
                    "@id": "ex:DreamWorksPictures"
                },
                {
                    "@id": "ex:ParticipantMedia"
                }
            ],
            "schema:actor": [
                {
                    "@id": "ex:MahershalaAli"
                },
                {
                    "@id": "ex:ViggoMortensen"
                }
            ],
            "schema:director": {
                "@id": "ex:PeterFarrelly"
            },
            "schema:genre": "Drama",
            "schema:duration": {
                "@value": "PT2H10M",
                "@type": "xsd:duration"
            },
            "schema:datePublished": {
                "@value": "2018-11-16",
                "@type": "xsd:date"
            },
            "schema:name": [
                {
                    "@language": "en",
                    "@value": "Green Book"
                },
                {
                    "@language": "es",
                    "@value": "Green Book"
                }
            ],
            "@type": "schema:Movie"
        },
        {
            "@id": "ex:TheHelp",
            "schema:productionCompany": [
                {
                    "@id": "ex:ParticipantMedia"
                },
                {
                    "@id": "ex:DreamWorksPictures"
                }
            ],
            "schema:actor": [
                {
                    "@id": "ex:OctaviaSpencer"
                },
                {
                    "@id": "ex:EmmaStone"
                },
                {
                    "@id": "ex:ViolaDavis"
                }
            ],
            "schema:director": {
                "@id": "ex:TateTaylor"
            },
            "schema:genre": "Drama",
            "schema:duration": {
                "@value": "PT2H26M",
                "@type": "xsd:duration"
            },
            "schema:datePublished": {
                "@value": "2011-08-10",
                "@type": "xsd:date"
            },
            "schema:name": [
                {
                    "@language": "en",
                    "@value": "The Help"
                },
                {
                    "@language": "es",
                    "@value": "Criadas y señoras"
                }
            ],
            "@type": "schema:Movie"
        },
        {
            "@id": "_:9a363d9731e2a0820a7e12addc01d5b8",
            "schema:ratingCount": {
                "@value": "260000",
                "@type": "xsd:integer"
            },
            "schema:ratingValue": {
                "@value": "7.8",
                "@type": "xsd:decimal"
            },
            "@type": "schema:AggregateRating"
        },
        {
            "@id": "ex:HiddenFigures",
            "schema:sameAs": {
                "@id": "https://www.wikidata.org/entity/Q23755544"
            },
            "schema:aggregateRating": {
                "@id": "_:9a363d9731e2a0820a7e12addc01d5b8"
            },
            "schema:productionCompany": [
                {
                    "@id": "ex:Fox2000Pictures"
                },
                {
                    "@id": "ex:CherninEntertainment"
                }
            ],
            "schema:actor": [
                {
                    "@id": "ex:MahershalaAli"
                },
                {
                    "@id": "ex:OctaviaSpencer"
                },
                {
                    "@id": "ex:TarajiPHenson"
                }
            ],
            "schema:director": {
                "@id": "ex:TheodoreMelfi"
            },
            "schema:genre": "Drama",
            "schema:duration": {
                "@value": "PT2H7M",
                "@type": "xsd:duration"
            },
            "schema:datePublished": {
                "@value": "2016-12-25",
                "@type": "xsd:date"
            },
            "schema:name": [
                {
                    "@language": "en",
                    "@value": "Hidden Figures"
                },
                {
                    "@language": "es",
                    "@value": "Figuras ocultas"
                }
            ],
            "@type": "schema:Movie"
        }
    ],
    "@context": {
        "schema": "https://schema.org/",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "ex": "http://example.org/cine/"
    }
}
```

![Validación y conversión RIOT Ejercicio 8](img/ej08_validacion.png)

**Enunciado de la consulta propuesta:**
Obtener el título en español, la fecha de estreno y el nombre del director de las películas estrenadas antes del 1 de enero de 2018, ordenadas cronológicamente por fecha de estreno. De forma opcional, se ha mostrado la fecha de nacimiento del director y, en caso de existir una valoración agregada, su puntuación media y el número total de votos.

```sparql
PREFIX schema: <https://schema.org/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?titulo ?estreno ?director ?nacimiento ?puntuacion ?votos
WHERE {
  ?pelicula a schema:Movie ;
            schema:name ?titulo ;
            schema:datePublished ?estreno ;
            schema:director ?dir .
  ?dir schema:name ?director .

  OPTIONAL { ?dir schema:birthDate ?nacimiento . }

  OPTIONAL {
    ?pelicula schema:aggregateRating ?rating .
    ?rating schema:ratingValue ?puntuacion ;
            schema:ratingCount ?votos .
  }

  FILTER (lang(?titulo) = "es")
  FILTER (?estreno < "2018-01-01"^^xsd:date)
}
ORDER BY ?estreno
```

![Resultado Ejercicio 8](img/ej08_resultado.png)
<!-- FIN RESPUESTA -->