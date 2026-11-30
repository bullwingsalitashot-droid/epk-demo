# EPK DJ — Demo

Demo de página EPK (Electronic Press Kit) para DJs, músicos y artistas.
Diseño oscuro con acentos morado/cian, responsive, formulario de booking por WhatsApp y secciones listas para personalizar.

## Cómo verla

Abre `index.html` en el navegador. Si quieres probarla como en producción:

```bash
cd demos/epk-dj
python3 -m http.server 8766
```

Luego entra a `http://127.0.0.1:8766`.

## Qué personalizar para cada cliente

| Elemento | Dónde buscarlo |
|---|---|
| Nombre artístico | `<h1 class="display">DJ NOVA</h1>`, logo `NOVA` y footer |
| WhatsApp | `573001234567` (aparece en el formulario, botón flotante y contacto) |
| Correo | `booking@djnova.com` |
| Instagram | `@djnova` y `https://instagram.com` |
| Fotos | Reemplaza `assets/hero.jpg`, `assets/dj.jpg`, `assets/crowd-1.jpg`, `assets/crowd-2.jpg` y `assets/crowd-3.jpg` |
| Bio, servicios, rider, mixes y testimonios | Texto directamente en `index.html` |
| Colores | Variables CSS al inicio: `--purple`, `--cyan`, `--bg` |

## Publicación

1. Crea un repositorio en GitHub (puede ser privado o público).
2. Sube el contenido de esta carpeta.
3. Activa GitHub Pages en `Settings → Pages → Deploy from branch → main / root`.
4. La URL queda como `https://usuario.github.io/repositorio/`.

Alternativa más rápida: arrastra la carpeta a [Netlify Drop](https://app.netlify.com/drop).

## Precio sugerido

- EPK completo: **$700.000 – $1.200.000 COP**
- Con fotos, textos y dominio propio: **$1.200.000 – $1.800.000 COP**
- Mantenimiento mensual: **$80.000 – $150.000 COP**

## Nota

El número de WhatsApp y el correo son de ejemplo. Cámbialos antes de mostrar la demo a un cliente real.
