# activa · páginas web

Repositorio de **todas las páginas web de activa**, Google for Education Partner. Se publica
completo en GitHub Pages: HTML, CSS y JavaScript tal cual, sin CI, sin bundler y sin ningún
paso de compilación.

**Portal:** <https://sanoapro.github.io/activa/>

| Página | URL | Qué es |
|---|---|---|
| **Kit comercial** | [/paginas/kit-comercial/](https://sanoapro.github.io/activa/paginas/kit-comercial/) | Una lámina con los accesos que el equipo comercial usa a diario, y su página **Privado** ([/privado/](https://sanoapro.github.io/activa/paginas/kit-comercial/privado/)): ligas para compartir, páginas internas y descargables. |
| **Cotizador 2026–2027** | [/paginas/cotizador/](https://sanoapro.github.io/activa/paginas/cotizador/) | Arma la propuesta del colegio: dispositivos, licenciamiento, capacitación y soporte. |
| **upgrade edu 2026–2027** | [/paginas/upgrade-edu/](https://sanoapro.github.io/activa/paginas/upgrade-edu/) | Deck de 33 diapositivas del programa comercial. Abre sin compilar nada. |
| **Padres de familia 2026–2027** | [/paginas/padres-de-familia/](https://sanoapro.github.io/activa/paginas/padres-de-familia/) | Deck de 17 diapositivas para las juntas con familias. Se lee igual en el proyector que en el teléfono de un padre. |
| **Arrendamiento** | [/paginas/arrendamiento/](https://sanoapro.github.io/activa/paginas/arrendamiento/) | Cotizador de Chromebooks en renta: mensualidad fija a 3 o 4 años. |
| **Compra directa** | [/paginas/compra/](https://sanoapro.github.io/activa/paginas/compra/) | Cotizador de catálogo abierto, por partida y con el IVA una sola vez, al final. |
| **G-Workspace** | [/paginas/g-workspace/](https://sanoapro.github.io/activa/paginas/g-workspace/) | Cotizador de licencias Google Workspace for Education: Education Plus o Teaching &amp; Learning, lado a lado. |
| **Precios 2026–2027** | [/paginas/precios/](https://sanoapro.github.io/activa/paginas/precios/) | Tres láminas: los paquetes, el precio por alumno y el desglose año por año. |
| **Consola de administración** | [/paginas/consola/](https://sanoapro.github.io/activa/paginas/consola/) | Manual de blindaje de la Google Admin Console: 18 partes y 438 ajustes con checklist. |
| **Proyecto Piloto** | [/paginas/piloto/](https://sanoapro.github.io/activa/paginas/piloto/) | Deck de 12 diapositivas: los seis pasos del piloto de cuatro semanas, qué pone cada quién y las condiciones. |
| **Uso responsable de la tecnología** | [/paginas/uso-responsable/](https://sanoapro.github.io/activa/paginas/uso-responsable/) | Página de lectura sobre el acuerdo de la SEP que restringe los celulares desde el 3 de noviembre de 2026, para familias y directivos. |
| **Comparativa de seguridad** | [/paginas/comparativa-seguridad/](https://sanoapro.github.io/activa/paginas/comparativa-seguridad/) | Estudio para directivos: Windows, iPad, Chromebook + Securly e iPad + Securly, con seis tablas y fuentes. Generada desde `fuente/`. |
| **One-pager upgrade edu** | [/paginas/one-pager/](https://sanoapro.github.io/activa/paginas/one-pager/) | Para el colegio: el programa completo en una página que se lee bien en el celular, con contacto directo del equipo comercial. Hoy abre con la Capacitación Canva. |
| **Quiénes somos** | [/paginas/quienes-somos/](https://sanoapro.github.io/activa/paginas/quienes-somos/) | Para colegios particulares: quién es activa y lo que ofrece, sin sesiones ni eventos. |
| **activa y la IA** *(solo liga directa)* | [/paginas/datos-ia/](https://sanoapro.github.io/activa/paginas/datos-ia/) | Deck de 10 diapositivas para reunión 1:1 con empresas de IA: quiénes somos, la alianza que proponemos y lo que conocemos del aula, con la privacidad primero. Sin contacto y sin nombres de colegio. No está en el portal ni en el kit. |
| **Organización ene–jun 2027** *(interna · solo liga directa)* | [/paginas/organizacion/](https://sanoapro.github.io/activa/paginas/organizacion/) | Para el equipo: quién hace qué, quién da seguimiento a quién, el camino de cada colegio, cierres, renovaciones y la reunión de equipo del 7 al 10 de enero. Sin nombres de colegios. |
| **Sector público Jalisco** | [/paginas/sector-publico-jalisco/](https://sanoapro.github.io/activa/paginas/sector-publico-jalisco/) | Ficha técnica para dependencias y escuelas públicas de Jalisco: seis servicios en viñetas, el detalle en «Ver más». |
| **Capacitación Canva** *(temporal)* | [/paginas/capacitacion-canva/](https://sanoapro.github.io/activa/paginas/capacitacion-canva/) | Liga corta para compartir la sesión del 12 de noviembre por WhatsApp. Lleva su propia vista previa y manda al one-pager. |
| **Capacitación IA** *(temporal)* | [/paginas/capacitacion-ia/](https://sanoapro.github.io/activa/paginas/capacitacion-ia/) | Liga de la sesión pasada (15 de octubre). Sigue mandando al one-pager, que hoy muestra la sesión vigente. |
| **Los cinco programas** *(interna · en Privado del kit)* | [/paginas/programas-activa/](https://sanoapro.github.io/activa/paginas/programas-activa/) | Para el equipo comercial: qué vende activa, a quién le habla y cómo explicar impulsa, eleva, motiva, beta e integra. En hojas imprimibles, con PDF descargable. |
| **Comparativa de competidores** *(interna · en Privado del kit)* | [/paginas/comparativa-competidores/](https://sanoapro.github.io/activa/paginas/comparativa-competidores/) | Para el equipo comercial: upgrade edu frente a Knotion, Santillana, AMCO, Luca y los demás, y cómo ganarle a cada uno. No va en el portal ni se manda a colegios; está en la página Privado del kit. |

Documento maestro de producto —fuente única y vigente— en
[`docs/portafolio-activa.md`](docs/portafolio-activa.md).

---

## Cómo está organizado

Una carpeta por página en `paginas/`, y lo reutilizable en `compartidos/`:

```text
index.html        Portal (índice de páginas)
paginas/          Una carpeta por página, con TODO lo suyo dentro
compartidos/      css · js · img/marcas · img/fotos-vendedores · lottie
docs/             Documentos de producto y de referencia
```

La guía completa —qué va en `compartidos/`, cómo se agrega una página nueva, qué revisar al
cambiar una URL— está en **[`docs/estructura.md`](docs/estructura.md)**. Conviene leerla antes
de meter un proyecto nuevo.

---

## Ver el sitio en local

Todas las páginas abren con doble clic, incluso desde `file://`. Para probarlas como se publican:

```bash
python -m http.server 8123
# abrir http://127.0.0.1:8123/
```

---

## Nada que compilar

Ninguna página tiene paso de build. Se edita un archivo, se recarga el navegador y se ve el
cambio; lo que está en el repositorio es exactamente lo que se publica. Sin CI, sin bundler, sin
`node_modules`.

---

## Movimiento

Todas las páginas comparten un solo motor de animación, en
[`compartidos/js/motion.js`](compartidos/js/motion.js) y
[`compartidos/css/motion.css`](compartidos/css/motion.css): revelado al entrar en pantalla,
cascadas, parallax, efectos de cursor, Lottie diferido y campo de partículas.

**Antes de animar una página nueva hay que leer la
[normativa de movimiento](docs/normativa-motion.md).** Fija cuatro reglas —un solo bucle de
render, nada de leer geometría en eventos, respeto a «reducir movimiento», y que nada se oculte
hasta que el motor confirme que corrió—, el catálogo de técnicas con su fragmento de código, las
prohibiciones y la lista de revisión previa a publicar.

---

## Publicación

GitHub Pages sirve la rama `main` tal cual (*Settings → Pages → Source: Deploy from a branch →
main / (root)*). Cada push republica, sin GitHub Actions de por medio. El `.nojekyll` evita que
GitHub procese la carpeta con Jekyll.

---

## Dependencias externas

Todo funciona sin conexión, con dos degradaciones controladas:

| Recurso | Origen | Si no hay red |
|---|---|---|
| Tipografías Sora / Inter Tight / IBM Plex Mono | Google Fonts | Cae a Segoe UI y a la pila del sistema. El diseño se mantiene. |
| Reproductor `lottie-web` | cdnjs | Cae a una animación CSS equivalente y la sección sigue explicándose. |

Lo demás es local. Los iconos son rutas SVG en línea; no hay fuente de iconos que pueda faltar.
El deck y el kit llevan sus imágenes en base64 dentro del HTML, por eso abren desde `file://`.

---

## Nota sobre material anterior

La presentación `activa - upgrade edu presentación.pptx` (112 MB) **quedó sustituida** por
`docs/portafolio-activa.md` y por el deck HTML. No se incluye en el repositorio: supera el límite
de 100 MB por archivo de GitHub, y su contenido ya está consolidado y actualizado en el documento
maestro. Consérvela fuera del repositorio como respaldo histórico.
