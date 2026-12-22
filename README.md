# leyes-estatales-mx

**5,780 ordenamientos de las 32 entidades de México, en Markdown:** constituciones, códigos, leyes, algunos reglamentos y las leyes de ingresos vigentes. Son 658,963 artículos, uno por encabezado.

> [!IMPORTANT]
> No oficial. No constituye opinión legal. Sólo el periódico oficial de cada entidad es fuente auténtica: antes de citar un artículo, confirma ahí que no haya reformas posteriores.

| Entidad | Ordenamientos | Leyes de ingresos | Fecha confirmada | Publicadas, sin fecha comprobable | Atrasadas | Faltan |
|:--|--:|--:|--:|--:|--:|--:|
| [Aguascalientes](estados/aguascalientes/README.md) | 167 | 10 | 166 | 0 | 1 | 1 |
| [Baja California](estados/baja-california/README.md) | 156 | 8 | 156 | 0 | 0 | 6 |
| [Baja California Sur](estados/baja-california-sur/README.md) | 151 | 6 | 11 | 140 | 0 | 8 |
| [Campeche](estados/campeche/README.md) | 168 | 0 | 165 | 2 | 1 | 7 |
| [Chiapas](estados/chiapas/README.md) | 140 | 1 | 139 | 1 | 0 | 1 |
| [Chihuahua](estados/chihuahua/README.md) | 179 | 0 | 9 | 170 | 0 | 5 |
| [Ciudad de México](estados/ciudad-de-mexico/README.md) | 167 | 0 | 161 | 5 | 1 | 9 |
| [Coahuila](estados/coahuila/README.md) | 201 | 0 | 5 | 190 | 5 | 8 |
| [Colima](estados/colima/README.md) | 157 | 1 | 148 | 8 | 1 | 10 |
| [Durango](estados/durango/README.md) | 153 | 0 | 100 | 49 | 4 | 1 |
| [Estado de México](estados/estado-de-mexico/README.md) | 211 | 2 | 208 | 1 | 2 | 4 |
| [Guanajuato](estados/guanajuato/README.md) | 113 | 1 | 112 | 1 | 0 | 0 |
| [Guerrero](estados/guerrero/README.md) | 150 | 0 | 10 | 138 | 2 | 5 |
| [Hidalgo](estados/hidalgo/README.md) | 162 | 1 | 158 | 0 | 4 | 3 |
| [Jalisco](estados/jalisco/README.md) | 289 | 113 | 152 | 136 | 1 | 27 |
| [Michoacán](estados/michoacan/README.md) | 147 | 0 | 103 | 9 | 35 | 4 |
| [Morelos](estados/morelos/README.md) | 143 | 0 | 17 | 120 | 4 | 4 |
| [Nayarit](estados/nayarit/README.md) | 138 | 0 | 10 | 127 | 1 | 1 |
| [Nuevo León](estados/nuevo-leon/README.md) | 180 | 0 | 142 | 38 | 0 | 2 |
| [Oaxaca](estados/oaxaca/README.md) | 191 | 1 | 187 | 3 | 1 | 5 |
| [Puebla](estados/puebla/README.md) | 147 | 1 | 143 | 4 | 0 | 1 |
| [Querétaro](estados/queretaro/README.md) | 117 | 0 | 8 | 108 | 0 | 2 |
| [Quintana Roo](estados/quintana-roo/README.md) | 163 | 23 | 160 | 2 | 0 | 7 |
| [San Luis Potosí](estados/san-luis-potosi/README.md) | 133 | 0 | 130 | 0 | 3 | 9 |
| [Sinaloa](estados/sinaloa/README.md) | 147 | 6 | 143 | 4 | 0 | 17 |
| [Sonora](estados/sonora/README.md) | 219 | 1 | 159 | 57 | 3 | 20 |
| [Tabasco](estados/tabasco/README.md) | 126 | 0 | 96 | 29 | 1 | 6 |
| [Tamaulipas](estados/tamaulipas/README.md) | 288 | 0 | 283 | 1 | 4 | 10 |
| [Tlaxcala](estados/tlaxcala/README.md) | 137 | 57 | 133 | 4 | 0 | 4 |
| [Veracruz](estados/veracruz/README.md) | 195 | 0 | 171 | 24 | 0 | 8 |
| [Yucatán](estados/yucatan/README.md) | 263 | 105 | 243 | 17 | 3 | 11 |
| [Zacatecas](estados/zacatecas/README.md) | 144 | 1 | 10 | 133 | 1 | 1 |
| **Total** | **5,442** | **338** | **3,838** | **1,521** | **78** | **207** |

## De dónde salen

- **349 textos base** (constituciones, códigos principales y leyes de uso diario): los consolida la **Suprema Corte de Justicia de la Nación**, reunidos a partir de datos abiertos con licencia CC0. Los que estaban atrasados se sustituyeron con el texto de su congreso.
- **Los demás** son el archivo que cada congreso tenía publicado el 19-12-2026, convertido a Markdown. El encabezado de cada uno enlaza al original (`source`).
- La lista de leyes de 27 entidades se tomó de la API abierta del [Observatorio Datos México](https://datosmexico.org), que también sirvió de respaldo para 168 archivos que el sitio del congreso no entregó. Las otras cinco (Coahuila, Colima, Estado de México, San Luis Potosí y Veracruz) y parte de Hidalgo se leyeron directamente de sus congresos.

Las leyes federales están en [leyes-mx](https://github.com/BEG-lag/leyes-mx).

## ¿Están vigentes?

Todos los textos se revisaron el 19-12-2026. El resultado va en `audit`, en el encabezado de cada archivo, y en [`catalogo.json`](catalogo.json).

| `audit` | Textos | Qué significa |
|:--|--:|:--|
| `coincide` | 3,809 | La fecha de última reforma del texto corresponde con la que publica el congreso |
| `mas_reciente` | 29 | El texto ya incluye una reforma posterior a la que muestra el congreso |
| `publicado` | 1,521 | Está en la lista del congreso, pero no hay dos fechas que comparar |
| `anual` | 338 | Ley de ingresos del ejercicio 2026 o 2027 |
| `atrasado` | 78 | Falta una reforma ya publicada. Si sólo la ha publicado el periódico oficial, `pending_reforms` dice cuál es, desde cuándo rige y qué artículos toca |
| `sin_confirmar` | 4 | No se encontró en la lista del congreso |
| `abrogado` | 63 | Ya no rige. Se conserva en [`historial/abrogadas`](historial/abrogadas) porque puede aplicar a asuntos anteriores |

**De los 349 textos base, 241 se buscaron además en los periódicos oficiales,** con cortes entre el 8 y el 19-12-2026. De los demás sólo hubo lista del congreso, otra fuente oficial o ninguna. A 35 les falta una reforma que su congreso aún no incorpora, y 12 tienen una aprobada cuya publicación no se pudo confirmar. El texto se deja como lo publica la fuente, y el encabezado lo advierte. Que un texto no lleve aviso no prueba que esté al día.

Que esté en la lista de un congreso no prueba que siga vigente: 62 leyes listadas ya estaban abrogadas. Se detectaron porque lo dice su título, porque otra ley del mismo estado las abrogó o porque una ley nacional sustituyó a las locales (procedimientos penales, ejecución penal, justicia para adolescentes y extinción de dominio).

**Los códigos de procedimientos civiles están por salir.** El Código Nacional de Procedimientos Civiles y Familiares los sustituye en cada entidad cuando su congreso lo declara y, a más tardar, el 1 de abril de 2027 (DOF 07-06-2023, artículo Segundo transitorio). En los de Baja California, Ciudad de México y Querétaro, `superseded_note` dice dónde se aplica ya. Antes de citar uno, confirma cuál rige.

**De tres reformas fiscales que rigen a partir del 1 de enero de 2027 ya está el texto nuevo:** las de los códigos fiscales de Quintana Roo y Tabasco, y la de la Ley de Hacienda de Tabasco. Las demás que rigen ese día sólo llevan aviso. En esas tres, el texto nuevo es el principal, y el que rige hasta el 31 de diciembre de 2026 se conserva en [`historial/`](historial).

## Qué no es

- **No está todo.** Faltan 207 ordenamientos cuya conversión no dio un texto confiable, cuyo archivo no está disponible o cuyo archivo oficial contiene otra ley: están en [`pendientes.json`](pendientes.json). Tampoco están los presupuestos de egresos, las tablas de valores catastrales ni las leyes de ingresos de años anteriores.
- **Los textos de los congresos se convirtieron de forma automática.** Se revisó que la numeración de artículos estuviera completa; cuando falta o se repite algún número, el encabezado lo dice (`numbering_gaps`). Las tablas pueden perder su forma.
- **Nadie cotejó los textos uno por uno** contra el periódico oficial.

## Formato

Un archivo por ordenamiento en `estados/<entidad>/`, con sus datos en el encabezado YAML y un encabezado `######` por artículo. Las notas de reforma van en cursivas. Las leyes de ingresos están en `estados/<entidad>/ingresos/`.

## Autor

Hecho por [Benjamín Esponda García](https://pivotek.mx). Los textos legales no son objeto de derecho de autor (artículo 14, fracción VIII, de la Ley Federal del Derecho de Autor). Lo demás, según [LICENSE.md](LICENSE.md).
