# leyes-estatales-mx

**349 ordenamientos de las 32 entidades de México, en Markdown:** constituciones, códigos civiles, penales, de procedimientos civiles y fiscales, y algunas leyes. Son 201,223 artículos, uno por encabezado.

> [!IMPORTANT]
> No oficial. No constituye opinión legal. Sólo el periódico oficial de cada entidad es fuente auténtica: antes de citar un artículo, confirma ahí que no haya reformas posteriores.

## De dónde salen

El texto es el que consolida la **Suprema Corte de Justicia de la Nación**, reunido a partir de datos abiertos con licencia CC0. El encabezado de cada archivo dice su fecha de corte (`captured`) y enlaza a la consulta oficial de la Corte.

Las leyes federales no están aquí: viven en [leyes-mx](https://github.com/BEG-lag/leyes-mx), que las toma directamente de la Cámara de Diputados.

## Qué no es

- **No están todas las leyes de cada estado.** Hay entre 9 y 13 por entidad.
- **Casi no hay historial.** Es el texto a la fecha en que se consultó (`captured`, en el encabezado). Sólo se guarda la versión anterior cuando la reforma publicada aún no rige.
- **Faltan números de fracción e inciso en 325 textos.** El contenido está completo, pero sin las etiquetas «I.» o «a)». En los 24 revisados el 19-12-2026 ya están.
- **No se cotejaron contra el periódico oficial.** La numeración de los artículos se revisó en los 349: en 26 falta algún número y en 41 hay alguno repetido.

## ¿Están vigentes?

El 19-12-2026 se comparó la fecha de última reforma de cada texto con la que publica el congreso de su entidad. El resultado está en la tabla de abajo, en el encabezado de cada archivo y en [`auditoria.json`](auditoria.json).

| Resultado | Textos | Qué significa |
|:--|--:|:--|
| Coincide | 171 | La fecha es la misma que publica el congreso |
| Atrasado | 1 | El congreso ya publica una reforma posterior que este texto no incluye |
| Abrogado | 1 | La Suprema Corte lo marca como abrogado. Se conserva porque puede regir asuntos anteriores |
| Sin confirmar | 176 | El congreso no publica la fecha, o su sitio no se pudo consultar |

**23 textos se pusieron al día el 19-12-2026** con el documento que publica su congreso. Sólo se sustituyeron los artículos que reformó algún decreto posterior a nuestro corte; el encabezado los enumera (`updated_articles`) y enlaza al documento (`congress_source`).

**Tres reformas fiscales rigen a partir del 1 de enero de 2027:** las de los códigos fiscales de Quintana Roo y Tabasco, y la de la Ley de Hacienda de Tabasco. De los dos códigos ya está aquí el texto nuevo, y el que rige hasta el 31 de diciembre de 2026 se conserva en [`historial/`](historial). La Ley de Hacienda de Tabasco todavía tiene el texto anterior.

Que la fecha coincida no prueba que el texto sea idéntico, y los congresos también se atrasan.

**Los códigos de procedimientos civiles están por salir.** El Código Nacional de Procedimientos Civiles y Familiares los sustituye en cada entidad cuando su congreso lo declara y, a más tardar, el 1 de abril de 2027 (DOF 07-06-2023, artículo Segundo transitorio). Antes de citar uno, confirma cuál rige.

## Los ordenamientos

**Aguascalientes**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_codigo_civil.md) | 2026-11-30 | 2,989 | Coincide |
| [Código de Procedimientos Civiles del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_codigo_de_procedimientos_civiles.md) | 2018-11-12 | 924 | Coincide |
| [Código Fiscal del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_codigo_fiscal.md) | 2025-12-26 | 310 | Coincide |
| [Código Penal para el Estado de Aguascalientes](estados/aguascalientes/aguascalientes_codigo_penal.md) | 2026-12-07 | 242 | Coincide |
| [Constitución Política del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_constitucion.md) | 2026-09-07 | 133 | Coincide |
| [Ley de Hacienda del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_ley_de_hacienda.md) | 2025-05-26 | 143 | Coincide |
| [Ley de Movilidad y Seguridad Vial del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_ley_de_movilidad.md) | 2026-05-22 | 393 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Aguascalientes](estados/aguascalientes/aguascalientes_ley_de_transparencia.md) | 2026-01-12 | 104 | Coincide |
| [Ley Municipal para el Estado de Aguascalientes](estados/aguascalientes/aguascalientes_ley_municipal.md) | 2026-11-30 | 193 | Coincide |

**Baja California**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Baja California](estados/baja-california/baja_california_codigo_civil.md) | 2026-11-13 | 2,939 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Baja California](estados/baja-california/baja_california_codigo_de_procedimientos_civiles.md) | 2018-11-30 | 1,011 | Sin confirmar |
| [Código Fiscal del Estado de Baja California](estados/baja-california/baja_california_codigo_fiscal.md) | 2024-03-15 | 203 | Sin confirmar |
| [Código Penal para el Estado de Baja California](estados/baja-california/baja_california_codigo_penal.md) | 2026-11-13 | 476 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Baja California](estados/baja-california/baja_california_constitucion.md) | 2026-11-27 | 113 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio de Inmuebles para el Estado Libre y Soberano de Baja California](estados/baja-california/baja_california_ley_de_condominio.md) | 2017-04-28 | 97 | Coincide |
| [Ley de Hacienda del Estado de Baja California](estados/baja-california/baja_california_ley_de_hacienda.md) | 2026-06-18 | 310 | Coincide |
| [Ley de Hacienda Municipal del Estado de Baja California](estados/baja-california/baja_california_ley_de_hacienda_municipal.md) | 2024-11-04 | 222 | Coincide |
| [Ley de Movilidad Sustentable y Transporte del Estado de Baja California](estados/baja-california/baja_california_ley_de_movilidad.md) | 2025-10-03 | 260 | Coincide |
| [Ley de Transparencia, Acceso a la Información Pública y Apertura Institucional para el Estado de Baja California](estados/baja-california/baja_california_ley_de_transparencia.md) | 2025-09-16 | 168 | Coincide |
| [Ley del Régimen Municipal para el Estado de Baja California](estados/baja-california/baja_california_ley_municipal.md) | 2026-02-27 | 71 | Coincide |
| [Ley de la Familia para el Estado de Baja California](estados/baja-california/baja_california_ley_para_la_familia.md) | 2023-12-08 | 39 | Coincide |

**Baja California Sur**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado Libre y Soberano de Baja California Sur](estados/baja-california-sur/baja_california_sur_codigo_civil.md) | 2026-09-08 | 3,022 | Coincide |
| [Código de Procedimientos Civiles para el Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_codigo_de_procedimientos_civiles.md) | 2025-04-30 | 1,007 | Coincide |
| [Código Fiscal del Estado y Municipios del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_codigo_fiscal.md) | 2024-12-20 | 320 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Baja California Sur](estados/baja-california-sur/baja_california_sur_codigo_penal.md) | 2026-10-28 | 440 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Baja California Sur](estados/baja-california-sur/baja_california_sur_constitucion.md) | 2026-09-08 | 182 | Coincide |
| [Ley sobre el Régimen de Propiedad en Condominio del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_de_condominio.md) | 2016-10-31 | 76 | Coincide |
| [Ley de Hacienda del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_de_hacienda.md) | 2025-12-31 | 148 | Coincide |
| [Ley de Movilidad y Seguridad Vial del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_de_movilidad.md) | 2023-07-26 | 73 | Coincide |
| [Ley de Tránsito Terrestre del Estado y Municipios de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_de_transito.md) | 2026-01-31 | 88 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_de_transparencia.md) | 2025-11-21 | 208 | Coincide |
| [Ley Orgánica del Gobierno Municipal del Estado de Baja California Sur](estados/baja-california-sur/baja_california_sur_ley_organica_municipal.md) | 2026-11-23 | 232 | Coincide |

**Campeche**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Campeche](estados/campeche/campeche_codigo_civil.md) | 2026-07-22 | 2,995 | Coincide |
| [Código de Procedimientos Civiles](estados/campeche/campeche_codigo_de_procedimientos_civiles.md) | 2016-03-31 | 1,493 | Sin confirmar |
| [Código Fiscal del Estado de Campeche](estados/campeche/campeche_codigo_fiscal.md) | 2025-12-29 | 248 | Coincide |
| [Código Penal del Estado de Campeche](estados/campeche/campeche_codigo_penal.md) | 2026-10-14 | 452 | Coincide |
| [Constitución Política del Estado de Campeche](estados/campeche/campeche_constitucion.md) | 2026-10-12 | 157 | Coincide |
| [Ley de Fraccionamientos, Unidades Habitacionales, Condominios y Uso de Inmuebles en Tiempo Compartido del Estado de Campeche](estados/campeche/campeche_ley_de_condominio.md) | 1980-05-15 | 130 | Coincide |
| [Ley de Hacienda del Estado de Campeche](estados/campeche/campeche_ley_de_hacienda.md) | 2025-12-29 | 154 | Coincide |
| [Ley de Hacienda de los Municipios del Estado de Campeche](estados/campeche/campeche_ley_de_hacienda_municipal.md) | 2022-04-28 | 163 | Coincide |
| [Ley de Movilidad y Seguridad Vial del Estado de Campeche](estados/campeche/campeche_ley_de_movilidad.md) | 2026-06-18 | 164 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Campeche](estados/campeche/campeche_ley_de_transparencia.md) | 2026-07-22 | 180 | Sin confirmar |
| [Ley de Vialidad, Tránsito y Control Vehicular del Estado de Campeche](estados/campeche/campeche_ley_de_vialidad.md) | 2026-06-08 | 137 | Sin confirmar |
| [Ley Orgánica de los Municipios del Estado de Campeche](estados/campeche/campeche_ley_organica_municipal.md) | 2026-10-28 | 208 | Sin confirmar |

**Chiapas**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Chiapas](estados/chiapas/chiapas_codigo_civil.md) | 2026-07-28 | 3,089 | Coincide |
| [Código de Procedimientos Civiles](estados/chiapas/chiapas_codigo_de_procedimientos_civiles.md) | 2019-01-23 | 1,031 | Coincide |
| [Código Fiscal del Estado de Chiapas](estados/chiapas/chiapas_codigo_fiscal.md) | 2025-12-10 | 555 | Coincide |
| [Código Penal para el Estado de Chiapas](estados/chiapas/chiapas_codigo_penal.md) | 2026-10-28 | 567 | Sin confirmar |
| [Constitución Política del Estado de Chiapas](estados/chiapas/chiapas_constitucion.md) | 2026-09-30 | 127 | Coincide |
| [Ley de Propiedad en Condominio de Inmuebles para el Estado de Chiapas](estados/chiapas/chiapas_ley_de_condominio.md) | 2015-12-31 | 127 | Coincide |
| [Ley de Hacienda Municipal](estados/chiapas/chiapas_ley_de_hacienda_municipal.md) | 2009-12-31 | 148 | Coincide |
| [Ley de Movilidad y Transporte del Estado de Chiapas](estados/chiapas/chiapas_ley_de_movilidad.md) | 2026-02-05 | 164 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Chiapas](estados/chiapas/chiapas_ley_de_transparencia.md) | 2026-06-17 | 190 | Coincide |
| [Ley de Desarrollo Constitucional en Materia de Gobierno y Administración Municipal del Estado de Chiapas](estados/chiapas/chiapas_ley_municipal.md) | 2026-09-03 | 236 | Coincide |

**Chihuahua**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Chihuahua](estados/chihuahua/chihuahua_codigo_civil.md) | 2024-08-24 | 3,004 | Sin confirmar |
| [Código de Procedimientos Civiles del Estado de Chihuahua](estados/chihuahua/chihuahua_codigo_de_procedimientos_civiles.md) | 2017-02-22 | 671 | Sin confirmar |
| [Código Fiscal del Estado de Chihuahua](estados/chihuahua/chihuahua_codigo_fiscal.md) | 2026-01-07 | 271 | Sin confirmar |
| [Código Municipal para el Estado de Chihuahua](estados/chihuahua/chihuahua_codigo_municipal.md) | 2026-08-29 | 240 | Sin confirmar |
| [Código Penal del Estado de Chihuahua](estados/chihuahua/chihuahua_codigo_penal.md) | 2026-08-29 | 421 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Chihuahua](estados/chihuahua/chihuahua_constitucion.md) | 2026-10-17 | 220 | Sin confirmar |
| [Ley de Movilidad y Seguridad Vial del Estado de Chihuahua](estados/chihuahua/chihuahua_ley_de_movilidad.md) | 2026-11-21 | 118 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Chihuahua](estados/chihuahua/chihuahua_ley_de_transparencia.md) | 2024-01-10 | 187 | Sin confirmar |
| [Ley de Vialidad y Tránsito para el Estado de Chihuahua](estados/chihuahua/chihuahua_ley_de_vialidad.md) | 2026-11-21 | 122 | Sin confirmar |

**Ciudad de México**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Distrito Federal](estados/ciudad-de-mexico/cdmx_codigo_civil.md) | 2026-08-20 | 3,198 | Coincide |
| [Código de Procedimientos Civiles para el Distrito Federal](estados/ciudad-de-mexico/cdmx_codigo_de_procedimientos_civiles.md) | 2026-07-06 | 1,184 | Sin confirmar |
| [Código Fiscal de la Ciudad de México](estados/ciudad-de-mexico/cdmx_codigo_fiscal.md) | 2026-10-08 | 624 | Coincide |
| [Código Penal para el Distrito Federal](estados/ciudad-de-mexico/cdmx_codigo_penal.md) | 2026-08-21 | 479 | Coincide |
| [Constitución Política de la Ciudad de México](estados/ciudad-de-mexico/cdmx_constitucion.md) | 2026-10-08 | 71 | Coincide |
| [Ley de Propiedad en Condominio de Inmuebles para el Distrito Federal](estados/ciudad-de-mexico/cdmx_ley_de_condominio.md) | 2023-08-04 | 89 | Coincide |
| [Ley de Movilidad de la Ciudad de México](estados/ciudad-de-mexico/cdmx_ley_de_movilidad.md) | 2025-08-27 | 264 | Coincide |
| [Ley de Transparencia para el Acceso y Socialización de la Información de la Ciudad de México](estados/ciudad-de-mexico/cdmx_ley_de_transparencia.md) | 2026-07-13 | 220 | Coincide |
| [Ley Orgánica de Alcaldías de la Ciudad de México](estados/ciudad-de-mexico/cdmx_ley_organica_de_alcaldias.md) | 2026-08-20 | 247 | Coincide |

**Coahuila**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_codigo_civil.md) | 2026-04-10 | 3,744 | Sin confirmar |
| [Código Procesal Civil para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_codigo_de_procedimientos_civiles.md) | 2019-10-18 | 1,222 | Coincide |
| [Código Fiscal para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_codigo_fiscal.md) | 2023-12-26 | 204 | Coincide |
| [Código Municipal para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_codigo_municipal.md) | 2026-05-19 | 424 | Coincide |
| [Código Penal de Coahuila de Zaragoza](estados/coahuila/coahuila_codigo_penal.md) | 2026-11-06 | 490 | Sin confirmar |
| [Constitución Política del Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_constitucion.md) | 2026-09-01 | 262 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio de Inmuebles para el Estado de Coahuila](estados/coahuila/coahuila_ley_de_condominio.md) | 2020-03-27 | 42 | Coincide |
| [Ley de Hacienda para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_ley_de_hacienda.md) | 2025-12-30 | 258 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_ley_de_transparencia.md) | 2025-06-27 | 146 | Sin confirmar |
| [Ley de Transporte y Movilidad Sustentable para el Estado de Coahuila de Zaragoza](estados/coahuila/coahuila_ley_de_transporte_y_movilidad.md) | 2025-05-20 | 382 | Coincide |
| [Ley para la Familia de Coahuila de Zaragoza](estados/coahuila/coahuila_ley_para_la_familia.md) | 2024-01-30 | 655 | Coincide |

**Colima**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Colima](estados/colima/colima_codigo_civil.md) | 2025-05-17 | 3,064 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Colima](estados/colima/colima_codigo_de_procedimientos_civiles.md) | 2021-07-17 | 1,122 | Sin confirmar |
| [Código Fiscal del Estado de Colima](estados/colima/colima_codigo_fiscal.md) | 2025-07-12 | 211 | Sin confirmar |
| [Código Penal para el Estado de Colima](estados/colima/colima_codigo_penal.md) | 2026-10-10 | 343 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Colima](estados/colima/colima_constitucion.md) | 2026-11-21 | 147 | Sin confirmar |
| [Ley de Condominios, Reglamentaria del Articulo 947 del Código Civil del Estado de Colima](estados/colima/colima_ley_de_condominio.md) | 2023-05-20 | 44 | Sin confirmar |
| [Ley de Hacienda del Estado de Colima](estados/colima/colima_ley_de_hacienda.md) | 2026-06-30 | 175 | Sin confirmar |
| [Ley de Movilidad Sustentable para el Estado de Colima](estados/colima/colima_ley_de_movilidad.md) | 2026-08-01 | 421 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Colima](estados/colima/colima_ley_de_transparencia.md) | 2025-11-10 | 175 | Sin confirmar |
| [Ley del Municipio Libre del Estado de Colima](estados/colima/colima_ley_municipal.md) | 2024-08-24 | 151 | Sin confirmar |

**Durango**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Durango](estados/durango/durango_codigo_civil.md) | 2026-11-15 | 2,967 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Durango](estados/durango/durango_codigo_de_procedimientos_civiles.md) | 2018-05-31 | 1,022 | Coincide |
| [Código Fiscal del Estado de Durango](estados/durango/durango_codigo_fiscal.md) | 2025-12-14 | 266 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Durango](estados/durango/durango_codigo_penal.md) | 2026-06-07 | 493 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Durango](estados/durango/durango_constitucion.md) | 2026-05-31 | 192 | Coincide |
| [Ley de Condominios del Estado de Durango](estados/durango/durango_ley_de_condominio.md) | 2022-11-20 | 91 | Coincide |
| [Ley de Hacienda del Estado de Durango](estados/durango/durango_ley_de_hacienda.md) | 2025-12-26 | 151 | Sin confirmar |
| [Ley de Hacienda para los Municipios del Estado de Durango](estados/durango/durango_ley_de_hacienda_municipal.md) | 2026-06-07 | 196 | Coincide |
| [Ley de Movilidad y Seguridad Vial para el Estado de Durango](estados/durango/durango_ley_de_movilidad.md) | 2025-10-23 | 80 | Coincide |
| [Ley de Tránsito para los Municipios del Estado de Durango](estados/durango/durango_ley_de_transito.md) | 2025-10-23 | 60 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Durango y Sus Municipios](estados/durango/durango_ley_de_transparencia.md) | 2025-12-27 | 198 | Coincide |
| [Ley Orgánica del Municipio Libre del Estado de Durango](estados/durango/durango_ley_organica_municipal.md) | 2026-06-02 | 247 | Sin confirmar |

**Estado de México**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de México](estados/estado-de-mexico/edomex_codigo_civil.md) | 2026-11-09 | 2,377 | Coincide |
| [Código de Procedimientos Civiles del Estado de México](estados/estado-de-mexico/edomex_codigo_de_procedimientos_civiles.md) | 2021-05-14 | 1,066 | Coincide |
| [Código Financiero del Estado de México y Municipios](estados/estado-de-mexico/edomex_codigo_financiero.md) | 2026-10-01 | 654 | Coincide |
| [Código Penal del Estado de México](estados/estado-de-mexico/edomex_codigo_penal.md) | 2026-11-24 | 442 | Coincide |
| [Constitución Política del Estado Libre y Soberano de México](estados/estado-de-mexico/edomex_constitucion.md) | 2026-09-25 | 159 | Sin confirmar |
| [Ley que Regula el Régimen de Propiedad en Condominio en el Estado de México](estados/estado-de-mexico/edomex_ley_de_condominio.md) | 2024-04-29 | 64 | Sin confirmar |
| [Ley de Movilidad y Seguridad Vial del Estado de México y Sus Municipios](estados/estado-de-mexico/edomex_ley_de_movilidad.md) | 2026-11-24 | 110 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de México y Municipios](estados/estado-de-mexico/edomex_ley_de_transparencia.md) | 2026-10-01 | 181 | Coincide |
| [Ley Orgánica Municipal del Estado de México](estados/estado-de-mexico/edomex_ley_organica_municipal.md) | 2026-12-11 | 246 | Coincide |

**Guanajuato**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Guanajuato](estados/guanajuato/guanajuato_codigo_civil.md) | 2026-11-25 | 3,106 | Coincide |
| [Código de Procedimientos Civiles del Estado de Guanajuato](estados/guanajuato/guanajuato_codigo_de_procedimientos_civiles.md) | 2026-07-03 | 942 | Coincide |
| [Código Fiscal para el Estado de Guanajuato](estados/guanajuato/guanajuato_codigo_fiscal.md) | 2025-12-31 | 257 | Coincide |
| [Código Penal del Estado de Guanajuato](estados/guanajuato/guanajuato_codigo_penal.md) | 2026-05-14 | 407 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Guanajuato](estados/guanajuato/guanajuato_constitucion.md) | 2026-11-06 | 148 | Sin confirmar |
| [Ley de Propiedad en Condominio de Inmuebles para el Estado de Guanajuato](estados/guanajuato/guanajuato_ley_de_condominio.md) | 2022-11-30 | 83 | Sin confirmar |
| [Ley de Hacienda para el Estado de Guanajuato](estados/guanajuato/guanajuato_ley_de_hacienda.md) | 2025-12-31 | 165 | Sin confirmar |
| [Ley de Movilidad del Estado de Guanajuato y Sus Municipios](estados/guanajuato/guanajuato_ley_de_movilidad.md) | 2026-11-10 | 336 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública para el Estado de Guanajuato](estados/guanajuato/guanajuato_ley_de_transparencia.md) | 2026-04-08 | 183 | Sin confirmar |

**Guerrero**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado Libre y Soberano de Guerrero, Número 358](estados/guerrero/guerrero_codigo_civil.md) | 2026-04-07 | 2,964 | Coincide |
| [Código Procesal Civil del Estado Libre y Soberano de Guerrero Número 364](estados/guerrero/guerrero_codigo_de_procedimientos_civiles.md) | 2022-12-30 | 799 | Coincide |
| [Código Fiscal del Estado de Guerrero Número 420](estados/guerrero/guerrero_codigo_fiscal.md) | 2025-12-23 | 237 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Guerrero, Número 499](estados/guerrero/guerrero_codigo_penal.md) | 2026-10-23 | 420 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Guerrero](estados/guerrero/guerrero_constitucion.md) | 2026-04-21 | 213 | Sin confirmar |
| [Ley Número 240 de Propiedad en Condominio para el Estado de Guerrero](estados/guerrero/guerrero_ley_de_condominio.md) | 2025-05-27 | 102 | Coincide |
| [Ley Número 419 de Hacienda del Estado de Guerrero](estados/guerrero/guerrero_ley_de_hacienda.md) | 2025-12-23 | 317 | Coincide |
| [Ley Número 492 de Hacienda Municipal del Estado de Guerrero](estados/guerrero/guerrero_ley_de_hacienda_municipal.md) | 2019-12-13 | 101 | Coincide |
| [Ley Número 849 de Movilidad y Seguridad Vial del Estado de Guerrero](estados/guerrero/guerrero_ley_de_movilidad.md) | 2026-03-13 | 102 | Coincide |
| [Ley Número 207 de Transparencia y Acceso a la Información Pública del Estado de Guerrero](estados/guerrero/guerrero_ley_de_transparencia.md) | 2024-03-12 | 228 | Sin confirmar |
| [Ley de Transporte y Vialidad del Estado de Guerrero](estados/guerrero/guerrero_ley_de_transporte.md) | 2025-12-23 | 179 | Sin confirmar |
| [Ley Orgánica del Municipio Libre del Estado de Guerrero](estados/guerrero/guerrero_ley_organica_municipal.md) | 2026-02-13 | 333 | Sin confirmar |

**Hidalgo**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Hidalgo](estados/hidalgo/hidalgo_codigo_civil.md) | 2025-08-22 | 3,136 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado Libre y Soberano de Hidalgo](estados/hidalgo/hidalgo_codigo_de_procedimientos_civiles.md) | 2017-06-26 | 977 | Sin confirmar |
| [Código Fiscal del Estado de Hidalgo](estados/hidalgo/hidalgo_codigo_fiscal.md) | 2025-12-31 | 282 | Sin confirmar |
| [Código Penal para el Estado de Hidalgo](estados/hidalgo/hidalgo_codigo_penal.md) | 2026-09-25 | 448 | Sin confirmar |
| [Constitución Política del Estado de Hidalgo](estados/hidalgo/hidalgo_constitucion.md) | 2026-07-08 | 179 | Sin confirmar |
| [Ley de Propiedad en Condominio de Inmuebles para el Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_condominio.md) | 2024-04-18 | 86 | Sin confirmar |
| [Ley de Hacienda del Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_hacienda.md) | 2025-12-31 | 137 | Sin confirmar |
| [Ley de Hacienda para los Municipios del Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_hacienda_municipal.md) | 2025-12-31 | 195 | Sin confirmar |
| [Ley de Movilidad y Transporte para el Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_movilidad.md) | 2026-11-26 | 310 | Sin confirmar |
| [Ley de Tránsito y Seguridad Vial para el Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_transito.md) | 2026-04-14 | 145 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública para el Estado de Hidalgo](estados/hidalgo/hidalgo_ley_de_transparencia.md) | 2026-10-06 | 173 | Sin confirmar |
| [Ley Orgánica Municipal para el Estado de Hidalgo](estados/hidalgo/hidalgo_ley_organica_municipal.md) | 2026-11-20 | 268 | Sin confirmar |
| [Ley para la Familia del Estado de Hidalgo](estados/hidalgo/hidalgo_ley_para_la_familia.md) | 2026-08-28 | 498 | Sin confirmar |

**Jalisco**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Jalisco](estados/jalisco/jalisco_codigo_civil.md) | 2026-10-29 | 3,213 | Coincide |
| [Código de Procedimientos Civiles del Estado de Jalisco](estados/jalisco/jalisco_codigo_de_procedimientos_civiles.md) | 2023-09-05 | 1,168 | Coincide |
| [Código Fiscal del Estado de Jalisco](estados/jalisco/jalisco_codigo_fiscal.md) | 2026-05-14 | 227 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Jalisco](estados/jalisco/jalisco_codigo_penal.md) | 2026-10-30 | 409 | Coincide |
| [Constitución Política del Estado de Jalisco](estados/jalisco/jalisco_constitucion.md) | 2026-12-04 | 125 | Coincide |
| [Ley de Hacienda del Estado de Jalisco](estados/jalisco/jalisco_ley_de_hacienda.md) | 2024-02-24 | 94 | Coincide |
| [Ley de Hacienda Municipal del Estado de Jalisco](estados/jalisco/jalisco_ley_de_hacienda_municipal.md) | 2025-10-16 | 336 | Coincide |
| [Ley de Movilidad, Seguridad Vial y Transporte del Estado de Jalisco](estados/jalisco/jalisco_ley_de_movilidad.md) | 2026-10-29 | 430 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Jalisco y Sus Municipios](estados/jalisco/jalisco_ley_de_transparencia.md) | 2023-08-03 | 149 | Coincide |
| [Ley del Gobierno y la Administración Pública Municipal del Estado de Jalisco](estados/jalisco/jalisco_ley_municipal.md) | 2026-03-07 | 183 | Coincide |

**Michoacán**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Michoacán de Ocampo](estados/michoacan/michoacan_codigo_civil.md) | 2026-04-27 | 2,191 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Michoacán de Ocampo](estados/michoacan/michoacan_codigo_de_procedimientos_civiles.md) | 2022-09-26 | 1,189 | Sin confirmar |
| [Código Familiar para el Estado de Michoacán de Ocampo](estados/michoacan/michoacan_codigo_familiar.md) | 2026-11-09 | 1,248 | Sin confirmar |
| [Código Fiscal del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_codigo_fiscal.md) | 2024-12-16 | 216 | Sin confirmar |
| [Código Penal para el Estado de Michoacán de Ocampo](estados/michoacan/michoacan_codigo_penal.md) | 2026-10-07 | 357 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Michoacán de Ocampo](estados/michoacan/michoacan_constitucion.md) | 2026-09-17 | 174 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio, Michoacán](estados/michoacan/michoacan_ley_de_condominio.md) | 2011-05-03 | 72 | Sin confirmar |
| [Ley de Hacienda del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_ley_de_hacienda.md) | 2026-03-23 | 84 | Sin confirmar |
| [Ley de Hacienda Municipal del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_ley_de_hacienda_municipal.md) | 2026-08-10 | 219 | Sin confirmar |
| [Ley de Movilidad y Seguridad Vial del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_ley_de_movilidad.md) | 2026-08-18 | 357 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_ley_de_transparencia.md) | 2026-05-26 | 166 | Sin confirmar |
| [Ley Orgánica Municipal del Estado de Michoacán de Ocampo](estados/michoacan/michoacan_ley_organica_municipal.md) | 2026-10-07 | 237 | Sin confirmar |

**Morelos**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado Libre y Soberano de Morelos](estados/morelos/morelos_codigo_civil.md) | 2026-05-13 | 2,571 | Sin confirmar |
| [Código Procesal Civil para el Estado Libre y Soberano de Morelos](estados/morelos/morelos_codigo_de_procedimientos_civiles.md) | 2024-09-04 | 1,066 | Sin confirmar |
| [Código Familiar para el Estado Libre y Soberano de Morelos](estados/morelos/morelos_codigo_familiar.md) | 2026-11-18 | 920 | Sin confirmar |
| [Código Fiscal para el Estado de Morelos](estados/morelos/morelos_codigo_fiscal.md) | 2026-03-02 | 284 | Sin confirmar |
| [Código Penal para el Estado de Morelos](estados/morelos/morelos_codigo_penal.md) | 2026-11-18 | 420 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Morelos](estados/morelos/morelos_constitucion.md) | 2026-01-27 | 184 | Sin confirmar |
| [Ley sobre el Régimen de Condominio de Inmuebles para el Estado de Morelos](estados/morelos/morelos_ley_de_condominio.md) | 2015-04-01 | 58 | Sin confirmar |
| [Ley General de Hacienda del Estado de Morelos](estados/morelos/morelos_ley_de_hacienda.md) | 2026-03-02 | 246 | Sin confirmar |
| [Ley General de Hacienda Municipal del Estado de Morelos](estados/morelos/morelos_ley_de_hacienda_municipal.md) | 2026-02-06 | 276 | Sin confirmar |
| [Ley de Movilidad, Transporte y Seguridad Vial del Estado de Morelos](estados/morelos/morelos_ley_de_movilidad.md) | 2026-04-23 | 215 | Sin confirmar |
| [Ley de Tránsito del Estado de Morelos](estados/morelos/morelos_ley_de_transito.md) | 2017-03-01 | 17 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Morelos](estados/morelos/morelos_ley_de_transparencia.md) | 2025-10-15 | 175 | Sin confirmar |
| [Ley Orgánica Municipal del Estado de Morelos](estados/morelos/morelos_ley_organica_municipal.md) | 2026-11-18 | 227 | Sin confirmar |

**Nayarit**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Nayarit](estados/nayarit/nayarit_codigo_civil.md) | 2025-12-17 | 2,965 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Nayarit](estados/nayarit/nayarit_codigo_de_procedimientos_civiles.md) | 2022-06-13 | 689 | Sin confirmar |
| [Código Fiscal del Estado de Nayarit](estados/nayarit/nayarit_codigo_fiscal.md) | 2022-12-19 | 183 | Coincide |
| [Código Penal para el Estado de Nayarit](estados/nayarit/nayarit_codigo_penal.md) | 2026-11-06 | 475 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Nayarit](estados/nayarit/nayarit_constitucion.md) | 2026-11-06 | 144 | Sin confirmar |
| [Ley que Regula el Régimen de Propiedad en Condominio de Bienes Inmuebles para el Estado de Nayarit](estados/nayarit/nayarit_ley_de_condominio.md) | 2016-11-08 | 70 | Coincide |
| [Ley de Hacienda del Estado de Nayarit](estados/nayarit/nayarit_ley_de_hacienda.md) | 2025-12-26 | 143 | Sin confirmar |
| [Ley de Hacienda Municipal del Estado de Nayarit](estados/nayarit/nayarit_ley_de_hacienda_municipal.md) | 2022-10-07 | 80 | Sin confirmar |
| [Ley de Movilidad del Estado de Nayarit](estados/nayarit/nayarit_ley_de_movilidad.md) | 2026-07-20 | 467 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Nayarit](estados/nayarit/nayarit_ley_de_transparencia.md) | 2026-01-28 | 172 | Sin confirmar |
| [Ley Municipal para el Estado de Nayarit](estados/nayarit/nayarit_ley_municipal.md) | 2026-10-02 | 288 | Coincide |

**Nuevo León**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Nuevo León](estados/nuevo-leon/nl_codigo_civil.md) | 2026-06-26 | 3,094 | Sin confirmar |
| [Código de Procedimientos Civiles del Estado de Nuevo León](estados/nuevo-leon/nl_codigo_de_procedimientos_civiles.md) | 2022-06-10 | 1,292 | Sin confirmar |
| [Código Fiscal del Estado de Nuevo León](estados/nuevo-leon/nl_codigo_fiscal.md) | 2023-01-13 | 266 | Sin confirmar |
| [Código Penal para el Estado de Nuevo León](estados/nuevo-leon/nl_codigo_penal.md) | 2026-11-13 | 599 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Nuevo León](estados/nuevo-leon/nl_constitucion.md) | 2026-07-06 | 215 | Coincide |
| [Ley de Propiedad en Condominio de Inmuebles para el Estado de Nuevo León](estados/nuevo-leon/nl_ley_de_condominio.md) | 2023-10-11 | 64 | Coincide |
| [Ley de Hacienda del Estado, Nuevo Leon](estados/nuevo-leon/nl_ley_de_hacienda.md) | 2023-01-25 | 321 | Coincide |
| [Ley de Hacienda para los Municipios del Estado de Nuevo León](estados/nuevo-leon/nl_ley_de_hacienda_municipal.md) | 2026-12-03 | 172 | Coincide |
| [Ley de Movilidad Sostenible, de Accesibilidad y Seguridad Vial para el Estado de Nuevo León](estados/nuevo-leon/nl_ley_de_movilidad.md) | 2026-10-30 | 294 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Nuevo León](estados/nuevo-leon/nl_ley_de_transparencia.md) | 2022-04-15 | 210 | Coincide |
| [Ley de Gobierno Municipal del Estado de Nuevo León](estados/nuevo-leon/nl_ley_municipal.md) | 2025-11-07 | 243 | Coincide |

**Oaxaca**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Oaxaca](estados/oaxaca/oaxaca_codigo_civil.md) | 2026-09-05 | 2,985 | Coincide |
| [Código de Procedimientos Civiles para el Estado de Oaxaca](estados/oaxaca/oaxaca_codigo_de_procedimientos_civiles.md) | 2021-03-13 | 1,014 | Coincide |
| [Código Familiar para el Estado de Oaxaca](estados/oaxaca/oaxaca_codigo_familiar.md) | 2026-09-26 | 1,077 | Coincide |
| [Código Fiscal para el Estado de Oaxaca](estados/oaxaca/oaxaca_codigo_fiscal.md) | 2025-12-10 | 300 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Oaxaca](estados/oaxaca/oaxaca_codigo_penal.md) | 2026-10-10 | 577 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Oaxaca](estados/oaxaca/oaxaca_constitucion.md) | 2026-08-01 | 156 | Coincide |
| [Ley que Regula el Régimen de Propiedad en Condominio de Inmuebles para el Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_condominio.md) | 2021-09-18 | 90 | Coincide |
| [Ley Estatal de Hacienda del Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_hacienda.md) | 2025-12-10 | 91 | Coincide |
| [Ley de Hacienda Municipal del Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_hacienda_municipal.md) | 2023-07-15 | 193 | Coincide |
| [Ley de Movilidad para el Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_movilidad.md) | 2026-05-23 | 277 | Sin confirmar |
| [Ley de Tránsito y Vialidad del Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_transito.md) | 2026-01-03 | 113 | Coincide |
| [Ley de Transparencia, Acceso a la Información Pública con Sentido Social y Buen Gobierno del Estado de Oaxaca](estados/oaxaca/oaxaca_ley_de_transparencia.md) | 2025-12-31 | 215 | Sin confirmar |
| [Ley Orgánica Municipal del Estado de Oaxaca](estados/oaxaca/oaxaca_ley_organica_municipal.md) | 2026-10-17 | 216 | Coincide |

**Puebla**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado Libre y Soberano de Puebla](estados/puebla/puebla_codigo_civil.md) | 2026-07-28 | 3,569 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado Libre y Soberano de Puebla](estados/puebla/puebla_codigo_de_procedimientos_civiles.md) | 2017-12-29 | 889 | Sin confirmar |
| [Código Fiscal del Estado de Puebla](estados/puebla/puebla_codigo_fiscal.md) | 2025-07-31 | 205 | Sin confirmar |
| [Código Penal del Estado Libre y Soberano de Puebla](estados/puebla/puebla_codigo_penal.md) | 2026-07-28 | 638 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Puebla](estados/puebla/puebla_constitucion.md) | 2026-07-15 | 144 | Sin confirmar |
| [Ley que Regula el Régimen de Propiedad en Condominio para el Estado de Puebla](estados/puebla/puebla_ley_de_condominio.md) | 2021-01-07 | 67 | Sin confirmar |
| [Ley de Hacienda para el Estado Libre y Soberano de Puebla](estados/puebla/puebla_ley_de_hacienda.md) | 2026-02-20 | 97 | Sin confirmar |
| [Ley de Hacienda Municipal del Estado Libre y Soberano de Puebla](estados/puebla/puebla_ley_de_hacienda_municipal.md) | 2023-12-15 | 115 | Sin confirmar |
| [Ley de Movilidad y Seguridad Vial del Estado de Puebla](estados/puebla/puebla_ley_de_movilidad.md) | 2025-06-18 | 175 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Puebla](estados/puebla/puebla_ley_de_transparencia.md) | 2026-06-30 | 195 | Sin confirmar |
| [Ley Orgánica Municipal del Estado de Puebla](estados/puebla/puebla_ley_organica_municipal.md) | 2026-07-28 | 315 | Sin confirmar |

**Querétaro**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Querétaro](estados/queretaro/queretaro_codigo_civil.md) | 2025-03-07 | 2,948 | Sin confirmar |
| [Código de Procedimientos Civiles del Estado de Querétaro](estados/queretaro/queretaro_codigo_de_procedimientos_civiles.md) | 2024-09-20 | 1,032 | Sin confirmar |
| [Código Fiscal del Estado de Querétaro](estados/queretaro/queretaro_codigo_fiscal.md) | 2025-12-23 | 228 | Sin confirmar |
| [Código Penal para el Estado de Querétaro](estados/queretaro/queretaro_codigo_penal.md) | 2026-07-15 | 410 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Querétaro](estados/queretaro/queretaro_constitucion.md) | 2026-07-15 | 46 | Sin confirmar |
| [Ley de Hacienda del Estado de Querétaro](estados/queretaro/queretaro_ley_de_hacienda.md) | 2026-07-17 | 234 | Sin confirmar |
| [Ley de Hacienda de los Municipios del Estado de Querétaro](estados/queretaro/queretaro_ley_de_hacienda_municipal.md) | 2024-09-20 | 188 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Querétaro](estados/queretaro/queretaro_ley_de_transparencia.md) | 2021-10-08 | 173 | Sin confirmar |
| [Ley Orgánica Municipal del Estado de Querétaro](estados/queretaro/queretaro_ley_organica_municipal.md) | 2026-08-07 | 183 | Sin confirmar |

**Quintana Roo**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Quintana Roo](estados/quintana-roo/quintana_roo_codigo_civil.md) | 2026-12-08 | 3,252 | Coincide |
| [Código de Procedimientos Civiles para el Estado Libre y Soberano de Quintana Roo](estados/quintana-roo/quintana_roo_codigo_de_procedimientos_civiles.md) | 2026-05-28 | 1,153 | **Abrogado** |
| [Código Fiscal del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_codigo_fiscal.md) | 2026-12-16 | 282 | Coincide (reforma en vigor el 2027-01-01) |
| [Código Penal para el Estado Libre y Soberano de Quintana Roo](estados/quintana-roo/quintana_roo_codigo_penal.md) | 2026-12-08 | 389 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Quintana Roo](estados/quintana-roo/quintana_roo_constitucion.md) | 2026-12-08 | 177 | Coincide |
| [Ley de Propiedad en Condominio de Inmuebles del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_de_condominio.md) | 2021-11-12 | 69 | Coincide |
| [Ley de Hacienda del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_de_hacienda.md) | 2025-12-16 | 119 | Coincide |
| [Ley de Hacienda de los Municipios del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_de_hacienda_municipal.md) | 2024-06-05 | 171 | Coincide |
| [Ley de Movilidad del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_de_movilidad.md) | 2026-12-08 | 342 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_de_transparencia.md) | 2025-11-25 | 197 | Coincide |
| [Ley de los Municipios del Estado de Quintana Roo](estados/quintana-roo/quintana_roo_ley_municipal.md) | 2026-12-07 | 263 | Coincide |

**San Luis Potosí**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_codigo_civil.md) | 2026-11-19 | 2,940 | Coincide |
| [Código de Procedimientos Civiles para el Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_codigo_de_procedimientos_civiles.md) | 2019-11-12 | 1,224 | Coincide |
| [Código Familiar para el Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_codigo_familiar.md) | 2026-12-03 | 569 | Coincide |
| [Código Fiscal del Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_codigo_fiscal.md) | 2025-12-24 | 193 | Coincide |
| [Código Penal del Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_codigo_penal.md) | 2026-12-01 | 441 | Coincide |
| [Constitución Política del Estado Libre y Soberano de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_constitucion.md) | 2026-09-28 | 146 | Coincide |
| [Ley sobre el Régimen de Propiedad en Condominio para el Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_de_condominio.md) | 2026-10-09 | 140 | Coincide |
| [Ley de Hacienda para el Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_de_hacienda.md) | 2026-11-20 | 168 | Coincide |
| [Ley de Hacienda para los Municipios de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_de_hacienda_municipal.md) | 2026-11-19 | 106 | Coincide |
| [Ley de Tránsito del Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_de_transito.md) | 2026-11-20 | 126 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_de_transparencia.md) | 2025-10-02 | 219 | Sin confirmar |
| [Ley Orgánica del Municipio Libre del Estado de San Luis Potosí](estados/san-luis-potosi/san_luis_potosi_ley_organica_municipal.md) | 2026-10-21 | 185 | Coincide |

**Sinaloa**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Sinaloa](estados/sinaloa/sinaloa_codigo_civil.md) | 2022-03-11 | 2,962 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Sinaloa](estados/sinaloa/sinaloa_codigo_de_procedimientos_civiles.md) | 2016-12-28 | 1,071 | Sin confirmar |
| [Código Familiar del Estado de Sinaloa](estados/sinaloa/sinaloa_codigo_familiar.md) | 2026-09-04 | 1,214 | Sin confirmar |
| [Código Fiscal del Estado de Sinaloa](estados/sinaloa/sinaloa_codigo_fiscal.md) | 2019-12-25 | 237 | Sin confirmar |
| [Código Penal para el Estado de Sinaloa](estados/sinaloa/sinaloa_codigo_penal.md) | 2026-10-07 | 467 | Sin confirmar |
| [Constitución Política del Estado de Sinaloa](estados/sinaloa/sinaloa_constitucion.md) | 2026-11-30 | 184 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio de Inmuebles para el Estado de Sinaloa](estados/sinaloa/sinaloa_ley_de_condominio.md) | 1992-01-17 | 50 | Sin confirmar |
| [Ley de Hacienda para el Estado de Sinaloa](estados/sinaloa/sinaloa_ley_de_hacienda.md) | 2026-07-17 | 179 | Sin confirmar |
| [Ley de Hacienda Municipal del Estado de Sinaloa](estados/sinaloa/sinaloa_ley_de_hacienda_municipal.md) | 2024-06-17 | 230 | Sin confirmar |
| [Ley de Movilidad y Seguridad Vial](estados/sinaloa/sinaloa_ley_de_movilidad.md) | 2026-07-22 | 478 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Sinaloa](estados/sinaloa/sinaloa_ley_de_transparencia.md) | 2022-09-23 | 217 | Coincide |
| [Ley de Gobierno Municipal del Estado de Sinaloa](estados/sinaloa/sinaloa_ley_municipal.md) | 2026-09-04 | 141 | Sin confirmar |

**Sonora**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Sonora](estados/sonora/sonora_codigo_civil.md) | 2021-05-14 | 3,535 | Sin confirmar |
| [Código de Familia para el Estado de Sonora](estados/sonora/sonora_codigo_de_familia.md) | 2023-01-16 | 567 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Sonora](estados/sonora/sonora_codigo_de_procedimientos_civiles.md) | 2018-10-01 | 923 | Sin confirmar |
| [Código Fiscal del Estado de Sonora](estados/sonora/sonora_codigo_fiscal.md) | 2025-12-12 | 292 | Sin confirmar |
| [Código Penal para el Estado de Sonora](estados/sonora/sonora_codigo_penal.md) | 2026-06-11 | 477 | Sin confirmar |
| [Constitución Política del Estado de Sonora](estados/sonora/sonora_constitucion.md) | 2026-11-01 | 200 | Sin confirmar |
| [Ley de Propiedad en Condominio de Inmuebles para el Estado de Sonora](estados/sonora/sonora_ley_de_condominio.md) | 2018-06-21 | 84 | Sin confirmar |
| [Ley de Hacienda del Estado de Sonora](estados/sonora/sonora_ley_de_hacienda.md) | 2025-12-26 | 415 | Sin confirmar |
| [Ley de Hacienda Municipal, Sonora](estados/sonora/sonora_ley_de_hacienda_municipal.md) | 2024-07-01 | 213 | Sin confirmar |
| [Ley de Tránsito del Estado de Sonora](estados/sonora/sonora_ley_de_transito.md) | 2025-12-12 | 256 | Sin confirmar |
| [Ley de Gobierno y Administración Municipal del Estado de Sonora](estados/sonora/sonora_ley_municipal.md) | 2026-10-13 | 475 | Sin confirmar |

**Tabasco**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Tabasco](estados/tabasco/tabasco_codigo_civil.md) | 2026-09-02 | 3,298 | Coincide |
| [Código de Procedimientos Civiles para el Estado de Tabasco](estados/tabasco/tabasco_codigo_de_procedimientos_civiles.md) | 2019-10-16 | 769 | Sin confirmar |
| [Código Fiscal del Estado de Tabasco](estados/tabasco/tabasco_codigo_fiscal.md) | 2026-12-12 | 232 | Coincide (reforma en vigor el 2027-01-01) |
| [Código Penal para el Estado de Tabasco](estados/tabasco/tabasco_codigo_penal.md) | 2026-09-12 | 461 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Tabasco](estados/tabasco/tabasco_constitucion.md) | 2026-08-26 | 99 | Coincide |
| [Ley de Condominios del Estado de Tabasco](estados/tabasco/tabasco_ley_de_condominio.md) | 2017-07-05 | 70 | Sin confirmar |
| [Ley de Hacienda del Estado de Tabasco](estados/tabasco/tabasco_ley_de_hacienda.md) | 2026-04-11 | 181 | **Atrasado** (2026-12-12, en vigor el 2027-01-01) |
| [Ley de Hacienda Municipal del Estado de Tabasco](estados/tabasco/tabasco_ley_de_hacienda_municipal.md) | 2020-08-21 | 160 | Sin confirmar |
| [Ley de Movilidad para el Estado de Tabasco](estados/tabasco/tabasco_ley_de_movilidad.md) | 2026-09-19 | 251 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Tabasco](estados/tabasco/tabasco_ley_de_transparencia.md) | 2025-11-19 | 192 | Sin confirmar |
| [Ley Orgánica de los Municipios del Estado de Tabasco](estados/tabasco/tabasco_ley_organica_municipal.md) | 2026-05-02 | 273 | Coincide |

**Tamaulipas**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Tamaulipas](estados/tamaulipas/tamaulipas_codigo_civil.md) | 2026-03-30 | 2,889 | Sin confirmar |
| [Código de Procedimientos Civiles del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_codigo_de_procedimientos_civiles.md) | 2017-12-18 | 980 | Sin confirmar |
| [Código Fiscal del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_codigo_fiscal.md) | 2025-12-16 | 212 | Sin confirmar |
| [Código Municipal para el Estado de Tamaulipas](estados/tamaulipas/tamaulipas_codigo_municipal.md) | 2026-11-12 | 482 | Sin confirmar |
| [Código Penal para el Estado de Tamaulipas](estados/tamaulipas/tamaulipas_codigo_penal.md) | 2026-12-04 | 624 | Sin confirmar |
| [Constitución Política del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_constitucion.md) | 2026-10-12 | 174 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio de Bienes Inmuebles para el Estado de Tamaulipas](estados/tamaulipas/tamaulipas_ley_de_condominio.md) | 2021-12-21 | 77 | Coincide |
| [Ley de Hacienda para el Estado de Tamaulipas](estados/tamaulipas/tamaulipas_ley_de_hacienda.md) | 2026-08-18 | 185 | Coincide |
| [Ley de Movilidad del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_ley_de_movilidad.md) | 2026-12-07 | 115 | Coincide |
| [Ley de Tránsito del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_ley_de_transito.md) | 2026-11-20 | 79 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Tamaulipas](estados/tamaulipas/tamaulipas_ley_de_transparencia.md) | 2026-08-18 | 176 | Coincide |

**Tlaxcala**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado Libre y Soberano de Tlaxcala](estados/tlaxcala/tlaxcala_codigo_civil.md) | 2024-06-18 | 3,139 | Coincide |
| [Código de Procedimientos Civiles para el Estado Libre y Soberano de Tlaxcala](estados/tlaxcala/tlaxcala_codigo_de_procedimientos_civiles.md) | 2018-09-04 | 1,614 | Coincide |
| [Código Financiero para el Estado de Tlaxcala y Sus Municipios](estados/tlaxcala/tlaxcala_codigo_financiero.md) | 2026-12-07 | 622 | Coincide |
| [Código Penal para el Estado Libre y Soberano de Tlaxcala](estados/tlaxcala/tlaxcala_codigo_penal.md) | 2026-06-05 | 483 | Coincide |
| [Constitución Política del Estado Libre y Soberano de Tlaxcala](estados/tlaxcala/tlaxcala_constitucion.md) | 2026-09-01 | 141 | Coincide |
| [Ley que Regula el Régimen de Propiedad en Condominio de Bienes Inmuebles para el Estado de Tlaxcala](estados/tlaxcala/tlaxcala_ley_de_condominio.md) | 2016-12-08 | 88 | Coincide |
| [Ley de Movilidad y Seguridad Vial del Estado de Tlaxcala](estados/tlaxcala/tlaxcala_ley_de_movilidad.md) | 2024-04-04 | 120 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Tlaxcala](estados/tlaxcala/tlaxcala_ley_de_transparencia.md) | 2026-03-12 | 188 | Coincide |
| [Ley Municipal del Estado de Tlaxcala](estados/tlaxcala/tlaxcala_ley_municipal.md) | 2026-05-15 | 172 | Coincide |

**Veracruz**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil para el Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_codigo_civil.md) | 2025-04-07 | 3,066 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Veracruz](estados/veracruz/veracruz_codigo_de_procedimientos_civiles.md) | 2020-07-03 | 837 | Sin confirmar |
| [Código Financiero para el Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_codigo_financiero.md) | 2026-01-12 | 397 | Sin confirmar |
| [Código Hacendario Municipal para el Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_codigo_hacendario_municipal.md) | 2026-09-18 | 499 | Sin confirmar |
| [Código Penal para el Estado Libre y Soberano de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_codigo_penal.md) | 2026-10-19 | 471 | Sin confirmar |
| [Constitución Política del Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_constitucion.md) | 2026-10-15 | 88 | Sin confirmar |
| [Ley Número 541 que Regula el Régimen de Propiedad en Condominio en el Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_ley_de_condominio.md) | 2009-04-15 | 77 | Coincide |
| [Ley Número 561 de Tránsito y Seguridad Vial para el Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_ley_de_transito.md) | 2021-03-22 | 166 | Coincide |
| [Ley Número 250 de Transparencia y Acceso a la Información Pública del Estado de Veracruz de Ignacio de la Llave](estados/veracruz/veracruz_ley_de_transparencia.md) | 2026-11-24 | 169 | Coincide |
| [Ley Número 9 Orgánica del Municipio Libre, Veracruz](estados/veracruz/veracruz_ley_organica_municipal.md) | 2026-12-10 | 252 | Coincide |

**Yucatán**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Yucatán](estados/yucatan/yucatan_codigo_civil.md) | 2025-12-31 | 2,678 | Sin confirmar |
| [Código de Familia para el Estado de Yucatán](estados/yucatan/yucatan_codigo_de_familia.md) | 2025-12-31 | 925 | Sin confirmar |
| [Código de Procedimientos Civiles de Yucatán](estados/yucatan/yucatan_codigo_de_procedimientos_civiles.md) | 2016-12-28 | 1,180 | Coincide |
| [Código Fiscal del Estado de Yucatán](estados/yucatan/yucatan_codigo_fiscal.md) | 2025-12-26 | 271 | Sin confirmar |
| [Código Penal del Estado de Yucatán](estados/yucatan/yucatan_codigo_penal.md) | 2026-11-03 | 501 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Yucatán](estados/yucatan/yucatan_constitucion.md) | 2026-11-05 | 131 | Sin confirmar |
| [Ley sobre el Régimen de Propiedad en Condominio del Estado de Yucatán](estados/yucatan/yucatan_ley_de_condominio.md) | 2025-04-17 | 68 | Coincide |
| [Ley General de Hacienda del Estado de Yucatán](estados/yucatan/yucatan_ley_de_hacienda.md) | 2025-12-31 | 243 | Sin confirmar |
| [Ley de Hacienda Municipal del Estado de Yucatán](estados/yucatan/yucatan_ley_de_hacienda_municipal.md) | 2020-06-24 | 175 | Coincide |
| [Ley de Movilidad y Seguridad Vial del Estado de Yucatán](estados/yucatan/yucatan_ley_de_movilidad.md) | 2025-12-31 | 178 | Coincide |
| [Ley de Tránsito y Vialidad del Estado de Yucatán](estados/yucatan/yucatan_ley_de_transito.md) | 2019-12-13 | 96 | Coincide |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Yucatán](estados/yucatan/yucatan_ley_de_transparencia.md) | 2025-08-28 | 95 | Coincide |
| [Ley de Gobierno de los Municipios del Estado de Yucatán](estados/yucatan/yucatan_ley_municipal.md) | 2026-07-28 | 316 | Coincide |

**Zacatecas**

| Ordenamiento | Última reforma | Artículos | Vigencia |
|:--|:--|--:|:--|
| [Código Civil del Estado de Zacatecas](estados/zacatecas/zacatecas_codigo_civil.md) | 2026-07-18 | 2,549 | Sin confirmar |
| [Código de Procedimientos Civiles para el Estado de Zacatecas](estados/zacatecas/zacatecas_codigo_de_procedimientos_civiles.md) | 2018-02-21 | 919 | Sin confirmar |
| [Código Familiar del Estado de Zacatecas](estados/zacatecas/zacatecas_codigo_familiar.md) | 2026-08-22 | 782 | Sin confirmar |
| [Código Fiscal del Estado de Zacatecas y Sus Municipios](estados/zacatecas/zacatecas_codigo_fiscal.md) | 2025-12-31 | 355 | Sin confirmar |
| [Código Penal para el Estado de Zacatecas](estados/zacatecas/zacatecas_codigo_penal.md) | 2026-09-16 | 478 | Sin confirmar |
| [Constitución Política del Estado Libre y Soberano de Zacatecas](estados/zacatecas/zacatecas_constitucion.md) | 2026-11-28 | 171 | Sin confirmar |
| [Ley de Hacienda del Estado de Zacatecas](estados/zacatecas/zacatecas_ley_de_hacienda.md) | 2026-08-22 | 153 | Sin confirmar |
| [Ley de Hacienda Municipal para el Estado de Zacatecas](estados/zacatecas/zacatecas_ley_de_hacienda_municipal.md) | 2014-12-03 | 78 | Sin confirmar |
| [Ley de Transparencia y Acceso a la Información Pública del Estado de Zacatecas](estados/zacatecas/zacatecas_ley_de_transparencia.md) | 2026-07-18 | 173 | Sin confirmar |
| [Ley de Transporte, Tránsito y Vialidad del Estado de Zacatecas](estados/zacatecas/zacatecas_ley_de_transporte.md) | 2026-09-30 | 147 | Sin confirmar |
| [Ley Orgánica del Municipio del Estado de Zacatecas](estados/zacatecas/zacatecas_ley_organica_municipal.md) | 2026-10-31 | 270 | Sin confirmar |

## Autor

Hecho por [Benjamín Esponda García](https://pivotek.mx). Los textos legales no son objeto de derecho de autor (artículo 14, fracción VIII, de la Ley Federal del Derecho de Autor).
