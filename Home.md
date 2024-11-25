### ENTREGA SEMANA 7 ‐ GRUPO 18

Enlace a incidencias reportadas: https://github.com/jameshell/PruebasAutomatizadas_Semana7/issues

### Funcinalidades a probar
* Crear post
* Editar Post
* Crear Tag
* Editar Tag
* Crear Miembros
* Modificar member
* Crear Page
* Editar Page

# Descripción de las estrategias usadas
## Pool de datos a-priori

Para la estrategia **pool de datos a-priori**, se crea un script en node.js donde se hace un llamado a la API de mockaroo se genera un pool de datos antes de ejecutar cypress, luego se mueven los archivos a la carpeta fixtures. 

El nombre del archivo del script es: ```apriori-gen.js```

Nombre de los archivos generados: ```members.json``` ```mockData.json``` ```page.json```


Un ejemplo de la solicitud de los datos para la generacion de datos apriori es la sigiente:
```
 const mockarooSchema = [
  { name: "id", type: "Row Number" },
  { name: "first_name", type: "First Name" },
  { name: "last_name", type: "Last Name" },
  { name: "email", type: "Email Address" },
  { name: "age", type: "Number", min: 18, max: 65 },
  { name: "tag_name", type: "Fake Company Name" },
  { name: "paragraphs_501", type: "Paragraphs", min:"5", max: "5"},
  { name: "paragraphs", type: "Paragraphs"}
];

```
## Pool de datos (pseudo) aleatorio dinámico
La estrategia **pool de datos (pseudo) aleatorio dinámico** trabajamos directamente con la API de mockaroo, corriendo la solicitud directamente en cada una de las pruebas, solicitando los datos que iban en el json de la solicitud a la API, jugando con 10 pool de datos con un random antes de la ejecucion de esta forma.
```
    let data = [];
    before(() => {
      cy.wrap(generatePosts(), { timeout: 10000 }).then((response) => {
          jsonData = response;
          const value = Math.floor(Math.random() * 10);
          data = jsonData[value];
      })
    });
```
## Escenario aleatorio
Para la estrategia **escenario aleatorio** hicimos uso de faker de difierente formas haciendo uso de diferentes funciones de la libreria como el siguiente ejemplo:
```
function longDescrption(longDesc = 500){
  
  let description = '';
  while(description.length < longDesc){
    description += '' + faker.lorem.paragraph();
  } 
  description = description.trim();
  return description;
}
```
# Tabla de enumeracion de pruebas 

N | ESCENARIO | DATOS | HERRAMIENTA | OBJETIVOS | FUNCIONALIDAD
-- | -- | -- | -- | -- | --
1 | 1_member_crear_nombre_correo_nota_valida.cy | aleatorio | cypress | Crear un member con datos Validos | MEMBER
2 | 2_member_crear_nombre_valido_y_correo_nota_invalido.cy | aleatorio | cypress | Crear un member nombre valido, el correo invalido y nota mas de 500 caracteres | MEMBER
3 | 3_member_crear_nombre_valido_y_correo_nota_vacio.cy | aleatorio | cypress | Crear un member nombre valido sin correo ni nota | MEMBER
4 | 4_member_crear_nombre_correo_nota_invalido.cy | aleatorio | cypress | Crear un member con nombe mas de 191 caracteres, correo invalido y nota con mas de 500 caracteres | MEMBER
5 | 5_member_crear_nombre_invalido_y_correo_nota_valido.cy | aleatorio | cypress | Crear un member con nombre mas de 191 caracteres, correo valido y nota valida | MEMBER
6 | 6_member_crear_nombre_invalido_y_correo_nota_vacio.cy | aleatorio | cypress | Crear un member con nombre mas de 191 caracteres, correo vacio y nota vacia | MEMBER
7 | 7_member_crear_nombre_vacio_y_correo_nota_invalido.cy | aleatorio | cypress | Crear un member con nombre vacio y correo invalido y nota mas de 500 caracteres | MEMBER
8 | 8_member_crear_nombre_vacio_y_correo_nota_valido.cy | aleatorio | cypress | Crear un member con nombre vacio y correo valido y nota valida | MEMBER
9 | 9_member_crear_nombre_nota_valido_y_correo_invalido.cy | aleatorio | cypress | Crear un member con nombre valido, nota valida y correo invalido | MEMBER
10 | 10_member_crear_nombre_nota_valido_y_correo_vacio.cy | aleatorio | cypress | Crear un member con nombre valido, nota valida y correo vacio | MEMBER
11 | 11_member_crear_nombre_nota_invalido_y_correo_vacio.cy | apriori | cypress | Crear un member con nombre invalido, nota invalida y correo vacio | MEMBER
12 | 12_member_crear_nombre_nota_invalido_y_correo_valido.cy | apriori | cypress | Crear un member con nombre invalido, nota invalida y correo valido | MEMBER
13 | 13_member_crear_nombre_nota_vacio_y_correo_Invalido.cy | apriori | cypress | Crear un member con nombre vacio, nota vacia y correo invalido | MEMBER
14 | 14_member_crear_nombre_nota_vacio_y_correo_valido.cy | apriori | cypress | Crear un member con nombre vacio, nota vacia y correo valido | MEMBER
15 | 15_member_crear_nombre_vacio_y_correo_valido_y_nota_invalido.cy | apriori | cypress | Crear un member con nombre vacio, correo valido y nota invalida | MEMBER
16 | 16_member_crear_nombre_vacio_y_correo_invalido_y_nota_valido.cy | apriori | cypress | Crear un member con nombre vacio correo invalido y nota valida | MEMBER
17 | 17_member_crear_nombre_valido_y_correo_vacio_y_nota_invalida.cy | apriori | cypress | Crear un member con nombre valido, correo vacio y nota invalida | MEMBER
18 | 18_member_crear_nombre_valido_y_correo_invalido_y_nota_vacia.cy | apriori | cypress | Crear un member con nombre valido, corrreo invalido y nota vacia | MEMBER
19 | 19_member_crear_nombre_invalido_y_correo_vacio_y_nota_valido.cy | apriori | cypress | Crear un member con nombre invalido, correo vacio y nota valida | MEMBER
20 | 20_member_crear_nombre_invalido_y_correo_valido_y_nota_vacia.cy | apriori | cypress | Crear un member con nombre invalido, correo valido y nota vacia | MEMBER
21 | 21_member_editar_nombre_correo_nota_valida.cy | pseudoaleatorio | cypress | Editar un member con datos Validos | MEMBER
22 | 22_member_editar_nombre_valido_y_correo_nota_invalido.cy | pseudoaleatorio | cypress | Editar un member nombre valido, el correo invalido y nota mas de 500 caracteres | MEMBER
23 | 23_member_editar_nombre_valido_y_correo_nota_vacio.cy | pseudoaleatorio | cypress | Editar un member nombre valido sin correo ni nota | MEMBER
24 | 24_member_editar_nombre_correo_nota_invalido.cy | pseudoaleatorio | cypress | Editar un member con nombe mas de 191 caracteres, correo invalido y nota con mas de 500 caracteres | MEMBER
25 | 25_member_editar_nombre_invalido_y_correo_nota_valido.cy | pseudoaleatorio | cypress | Editar un member con nombre mas de 191 caracteres, correo valido y nota valida | MEMBER
26 | 26_member_editar_nombre_invalido_y_correo_nota_vacio.cy | pseudoaleatorio | cypress | Editar un member con nombre mas de 191 caracteres, correo vacio y nota vacia | MEMBER
27 | 27_member_editar_nombre_vacio_y_correo_nota_invalido.cy | pseudoaleatorio | cypress | Editar un member con nombre vacio y correo invalido y nota mas de 500 caracteres | MEMBER
28 | 28_member_editar_nombre_vacio_y_correo_nota_valido.cy | pseudoaleatorio | cypress | Editar un member con nombre vacio y correo valido y nota valida | MEMBER
29 | 29_member_editar_nombre_nota_valido_y_correo_invalido.cy | pseudoaleatorio | cypress | Editar un member con nombre valido, nota valida y correo invalido | MEMBER
30 | 30_member_editar_nombre_nota_valido_y_correo_vacio.cy | pseudoaleatorio | cypress | Editar un member con nombre valido, nota valida y correo vacio | MEMBER
31 | 31_crear_page_completo | apriori | cypress | Crear un page | PAGE
32 | 27_crear_page_completo_sin_titulo_con_cuerpo | apriori | cypress | Crear page sin titulo y con cuerpo | PAGE
33 | 28_crear_page_completo_con_titulo_mayor_255_caracteres | apriori | cypress | Crear page con titulo mayor a 255 caracteres | PAGE
34 | 29_crear_page_completo_sin_titulo_con_cuerpo_1000_caracteres | apriori | cypress | Crear page sin titulo y con cuerpo de 1000 caracteres | PAGE
35 | 30_crear y editar_page_pero_borrar_datos_y_actualizar | apriori | cypress | Crear y editar page pero borrar datos y actualizar | PAGE
36 | 31_draft_con_titulo_mayor_255_caracteres | apriori | cypress | Crear draft con titulo mayor a 255 caracteres | PAGE
37 | 32_draft_sin_titulo_cuerpo_menor_255_caracteres | apriori | cypress | Crear draft sin titulo y cuerpo menor a 255 caracteres | PAGE
38 | 33_draft_con_titulo_menor_255_caracteres | apriori | cypress | Crear draft con titulo menor a 255 caracteres | PAGE
39 | 26_update_page_completo_desde_actualizar | pseudoaleatorio | cypress | Actualizar un page con datos completos | PAGE
40 | 27_Update_page_titulo_mayor_255_caracteres | pseudoaleatorio | cypress | Actualizar un page con titulo mayor a 255 caracteres | PAGE
41 | 28_Update_page_sin_titulo_y_cuerpo_mayor_1000_caracteres | pseudoaleatorio | cypress | Actualizar page sin titulo y con cuerpo mayor a 1000 caracteres | PAGE
42 | 29_Update_page_cambiar_URL_pageSetting | pseudoaleatorio | cypress | Actualizar page y cambiar URL | PAGE
43 | 30_Update_page_agregar_header_escribir_datos | pseudoaleatorio | cypress | Actualizar page y agregar header | PAGE
44 | 31_Update_page_agregar_markdown_escribir_datos | pseudoaleatorio | cypress | Actualizar page y agregar markdown | PAGE
45 | 32_Update_page_agregar_tag | pseudoaleatorio | cypress | Actualizar page y agregar tag | PAGE
46 | 33_Update_page_tag | pseudoaleatorio | cypress | Actualizar page y actualizar exceprt | PAGE
47 | 34_Update_page_excerpt_255 | pseudoaleatorio | cypress | Actualizar page exceprt 255 | PAGE
48 | 34_Update_page_excerpt_1000 | pseudoaleatorio | cypress | Actualizar page exceprt 1000 | PAGE
49 | 33_Update_page_excerpt_menos_de_255 | pseudoaleatorio | cypress | Actualizar page excerpt con menos de 255 | PAGE
50 | 41_creacion_page | aleatorio | cypress | Crear un page | PAGE
51 | 42_creacion_page_sin_titulo_informacion_body | aleatorio | cypress | Crear page sin titulo, informacion y body | PAGE
52 | 43_Verificar_creacion_de_pages_con_un_titulo_de_255_caracteres | aleatorio | cypress | Crear page con titulo de 255 caracteres | PAGE
53 | 44_creacion_page_informacion_body_1000_caracteres | aleatorio | cypress | Crear page con informacion y body mayor a 1000 caracteres | PAGE
54 | 45_crear_llenar_y_editar_datos_vacios | aleatorio | cypress | Crear page y editar con datos vacios | PAGE
55 | 46_Verificar_creacion_de_pages_en_draft_con_un_titulo_de_256_caracteres | aleatorio | cypress | Creacion un draft de page con un titulo mayor a 256 caracteres | PAGE
56 | 47_Verificar_creacion_de_pages_en_draft_con_un_titulo_menor_255_caracteres | aleatorio | cypress | Creacion un draft de page con un titulo menor a 255 caracteres | PAGE
57 | 48_Verificar_creacion_de_pages_en_draft_con_un_cuerpo_menor_255_caracteres | aleatorio | cypress | Creacion un draft de page con un cuerpo menor a 255 caracteres | PAGE
58 | 49_actualizar_pages_con_un_cuerpo_menor_255_caracteres | aleatorio | cypress | Actualizar pages con un cuerpo menor a 255 caracteres | PAGE
59 | 50_actualizar_pages_con_un_cuerpo__1000_caracteres | aleatorio | cypress | Actualizar pages con un cuerpo mayor a 1000 caracteres | PAGE
60 | 51_actualizar_pages_con_un_titulo_mayor__256_caracteres | aleatorio | cypress | Actualizar pages con un titulo mayor a 256 caracteres | PAGE
61 | 61_publish_post_excerpt_300_caracteres | aleatorio | cypress | Publicar un post con Excerpt igual a 300 caracteres | POST
62 | 62_publish_post_excerpt_301_caracteres_negative | aleatorio | cypress | Publicar un post con Excerpt igual a 301 caracteres | POST
63 | 63_publish_post_title_256_caracteres_no_description_positive | aleatorio | cypress | Publicar con título que contiene más de 255 caracteres sin descripción | POST
64 | 64_publish_post_title_257_caracteres_no_description_negative | aleatorio | cypress | Publicar con título que contiene más de 256 caracteres y sin descripción | POST
65 | 65_publish_post_description_400_words_no_title_positive | aleatorio | cypress | Publicar post con solo descripción igual a 400 palabras | POST
66 | 66_publish_post_title_and_description_valid | aleatorio | cypress | Publicar post con titulo y  descripcion validos | POST
67 | 67_publish_post_insert_other_URL_in_content | aleatorio | cypress | Publicar Post insertando URL pseudo aleatoria en contenido | POST
68 | 68_publish_post_with_valid_date | aleatorio | cypress | Publicar Post con una fecha valida y titulo | POST
69 | 69_publish_post_with_invalid_date | aleatorio | cypress | Publicar Post con una fecha invalida ,numero entero de 10 digitos | POST
70 | 70_publish_post_with _title_metadata_60_caracteres | aleatorio | cypress | Publicar post con titulo valido y titulo en MetaData de 60 caracteres | POST
71 | 71_publish_post_with _title_metadata_61_caracteres | apriori | cypress | Publicar post con titulo valido y titulo en MetaData de 61 caracteres(negativo) | POST
72 | 72_publish_post_with_description_and_title_in_metadata | apriori | cypress | Publicar post con metada data, titulo y descripcion recomendados | POST
73 | 73_publish_post_with_title_in_facebookCard_300_caracteres_positive | apriori | cypress | Publicar post con facebook card title 300 caracteres positivo | POST
74 | 74_publish_post_with_title_in_facebookCard_301_caracteres_negative | apriori | cypress | Publicar post con facebook card title 301 caracteres negativo | POST
75 | 75_publish_post_with_description_in_facebookCard_500_caracteres_positive | apriori | cypress | Publicar post con facebook card description  500 caracteres positivo | POST
76 | 76_publish_post_with_description_in_facebookCard_501_caracteres_negative | apriori | cypress | Publicar post con facebook card description  501 caracteres negativo | POST
77 | 77_publish_post_with_title_in_xCard_300_caracteres_positive | apriori | cypress | Publicar post con  Xcard title 300 caracteres positivo | POST
78 | 78_publish_post_with_title_in_xCard_301_caracteres_negative | apriori | cypress | Publicar post con Xcard title 301 caracteres negativo | POST
79 | 79_publish_post_with_description_in_xCard_500_caracteres_positive | apriori | cypress | Publicar post Xcard description  500 caracteres positivo | POST
80 | 80_publish_post_with_description_in_xCard_500_caracteres_negative | apriori | cypress | Publicar post Xcard description  501 caracteres negativo | POST
81 | 81_create_post_empty_with_excerpt_300_caracteres | pseudoaleatorio | cypress | Publicar un post con Excerpt igual a 300 caracteres | POST
82 | 82_create_post_metada_with_Url_canonica | pseudoaleatorio | cypress | Publicar un post con Excerpt igual a 301 caracteres | POST
83 | 83_create_post_empty_with_XCard_full | pseudoaleatorio | cypress | Publicar post vacio, con XCard completa | POST
84 | 84_publish_post_insert_html | pseudoaleatorio | cypress | Publicar post insertando html en description | POST
85 | 85_create_post_empty_with_facebookCard_full | pseudoaleatorio | cypress | Publicar post vacio, con facebookCard completa | POST
86 | 86_publish_post_insert_email_content | pseudoaleatorio | cypress | Publicar post insertando email content en description | POST
87 | 87_create_post_empty_with_tag | pseudoaleatorio | cypress | crear post vacio con tag | POST
88 | 88_publish_post_with_title_description_tag | pseudoaleatorio | cypress | Publicar Post con datos validos y tag | POST
89 | 89_publish_post_with_title_description_url | pseudoaleatorio | cypress | Publicar Post con datos validos y URL | POST
90 | 90_publish_post_with _title_description_image | pseudoaleatorio | cypress | Publicar post con titulo, descripcion e imagen | POST
91 | 91_tag_datos_validos | a priori | cypress | Crear tag con datos validos | TAG
92 | 92_tag_nombre_invalido | a priori | cypress | Crear tag con titulo que contiene mas de 191 caracteres | TAG
93 | 93_tag_nombre_con_espacios | apriori | cypress | Crear tag con titulo que contiene espacios vacios | TAG
94 | 94_tag_slug_invalido | a priori | cypress | Crear tag con slug mayor a 191 caracteres | TAG
95 | 95_tag_color_invalido | apriori | cypress | Crear tag con color invalido | TAG
96 | 96_fb_title_invalido | apriori | cypress | Crear tag con FacebookCard Title mayor a 100 caracteres | TAG
97 | 97_tag_titulo_y_color_invalidos | apriori | cypress | Crear tag con Titulo y color tienen datos invalidos | TAG
98 | 98_tag_nombre_y_descripcion_invalidos | apriori | cypress | Crear tag con Nombre y descripcion tienen datos invalidos | TAG
99 | 99_tag_slug_y_color_invalidos | apriori | cypress | Crear tag con Slug y Color tienen datos invalidos | TAG
100 | 100_tag_nombre_y_slug_invalidos | apriori | cypress | Crear tag con Nombre y Slug tienen datos invalidos | TAG
101 | 101_tag_descripcion_invalido | pseudoaleatorio | cypress | Crear tag con con descripcion mayor a 500 caracteres | TAG
102 | 102_tag_descripcion_fb_invalido | pseudoaleatorio | cypress | Crear tag con FacebookDescription mayor a 500 caracteres | TAG
103 | 103_tag_metadata_tittle_invalido | pseudoaleatorio | cypress | Crear tag con Meta - title mayor a 300 caracteres | TAG
104 | 104_tag_metadata_descripcion_invalido | pseudoaleatorio | cypress | Crear tag con Meta - description mayor a 500 caracteres | TAG
105 | 105_tag_metadata_url_valido | pseudoaleatorio | cypress | Crear tag con Meta - canonical Url valido | TAG
106 | 106_tag_title_xcard_invalido | pseudoaleatorio | cypress | Crear tag con Xcard Title mayor a 300 caracteres | TAG
107 | 107_tag_descripcion_xcard_invalido | pseudoaleatorio | cypress | Crear tag con Xcard description mayor a 500 caracteres | TAG
108 | 108_tag_meta_tittle_y_descripcion_invalidos | pseudoaleatorio | cypress | Crear tag con Meta - nombre y descripcion invalidos | TAG
109 | 109_tag_xcard_title_y_descripcion_invalidos | pseudoaleatorio | cypress | Crear tag con Xcard - titulo y descripcion invalidos | TAG
110 | 110_tag_fb_title_y_descripcion_invalidos | pseudoaleatorio | cypress | Crear tag con Facebook - titulo y descripcion invalidos | TAG
111 | 111_tag_descripcion_invalido | aleatorio | cypress | Crear tag con con descripcion mayor a 500 caracteres | TAG
112 | 112_tag_descripcion_fb_invalido | aleatorio | cypress | Crear tag con FacebookDescription mayor a 500 caracteres | TAG
113 | 113_tag_metadata_tittle_invalido | aleatorio | cypress | Crear tag con Meta - title mayor a 300 caracteres | TAG
114 | 114_tag_metadata_descripcion_invalido | aleatorio | cypress | Crear tag con Meta - description mayor a 500 caracteres | TAG
115 | 115_tag_metadata_url_valido | aleatorio | cypress | Crear tag con Meta - canonical Url valido | TAG
116 | 116_tag_title_xcard_invalido | aleatorio | cypress | Crear tag con Xcard Title mayor a 300 caracteres | TAG
117 | 117_tag_descripcion_xcard_invalido | aleatorio | cypress | Crear tag con Xcard description mayor a 500 caracteres | TAG
118 | 118_tag_meta_tittle_y_descripcion_invalidos | aleatorio | cypress | Crear tag con Meta - nombre y descripcion invalidos | TAG
119 | 119_tag_xcard_title_y_descripcion_invalidos | aleatorio | cypress | Crear tag con Xcard - titulo y descripcion invalidos | TAG
120 | 120_tag_fb_title_y_descripcion_invalidos | aleatorio | cypress | Crear tag con Facebook - titulo y descripcion invalidos | TAG

