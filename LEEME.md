# Web de Yeite

La página está publicada en **https://yeite-banda.netlify.app**.
Cada vez que se guarda un cambio acá en GitHub, Netlify la actualiza sola en un minuto.

## Cómo cambiar algo (sin instalar nada)

1. Entrá a este repositorio y tocá `index.html`.
2. Tocá el lápiz ✏️ (arriba a la derecha del archivo).
3. Buscá el texto con Cmd+F (Ctrl+F en Windows), cambialo y nada más.
4. Tocá el botón verde **Commit changes**, escribí qué cambiaste (ej. "agrego fecha 22/11") y elegí **Create a new branch for this commit and start a pull request**. Confirmá con **Propose changes**.
5. En la pantalla que sigue tocá **Create pull request**, y después **Merge pull request** → **Confirm merge**. (La rama `main` está protegida: los cambios entran siempre por un pull request, no hace falta que nadie lo apruebe.)
6. Esperá un minuto y recargá la web.

## Lo más común

**La próxima fecha:** en `index.html` buscá `PRÓXIMA FECHA`. Ahí cambiás el día (el texto y también el `datetime`, que va año-mes-día) y el lugar. Cuando pase el show, borrá esa sección, desde `<section` hasta su `</section>`, y sumalo en "Dónde tocamos".

**Un show que ya tocaron:** en `index.html` buscá `Dónde tocamos` y sumá una línea así, debajo de la última:
`<dt>22/11/2026</dt><dd>Casa Sonora, Ituzaingó</dd>`

**Cambiar una foto:** subí la foto nueva con el MISMO nombre (ej. `mati.jpg`) con **Add file → Upload files**. Reemplaza a la anterior.
Ojo con `banda-1.jpg`, la de la portada: el nombre pasa por detrás de la banda gracias a `banda-1-recorte.webp`, que es la silueta de esa misma foto. Si cambiás la foto, borrá también en `index.html` la línea `<img>` que dice `banda-1-recorte.webp`, o pedí un recorte nuevo.

## Para no romper nada
- Cambiá solo el texto que está entre `>` y `<`. No borres los `<` `>` ni las comillas.
- Si algo se rompe: tocá el archivo → **History** → abrí la versión anterior y volvé a guardarla, o avisale a Eze.
