# El avatar de Max

Un avatar que se arrastra, se lanza, suena y cambia de piel. **[Pruébalo](https://ismeduza.github.io/IsMeduza/avatar/)**

[![Seis avatares saltando de cuerpo en cuerpo](../img/avatares.svg)](https://ismeduza.github.io/IsMeduza/avatar/)

- 36 estilos y 10 paletas dibujados en vivo con WebGL 2
- Física de muelle y sonidos sintetizados con Web Audio
- Descarga en PNG a 2048 × 2048 px
- A pantalla completa y sin scroll, en ordenador y en móvil
- Un solo archivo HTML más el favicon, sin dependencias ni compilación (solo carga una fuente de Google Fonts)

## Controles

| Acción | Resultado |
|---|---|
| Arrastrar el rombo y soltarlo | Vuelve con rebote |
| Tocar el rombo | Gira |
| `←` `→` con el avatar enfocado | Cambia de estilo |
| `Espacio` con el avatar enfocado | Estilo y color al azar |
| `M` | Activa o apaga el sonido |

Cada combinación tiene su enlace: `#estilo-paleta`, por ejemplo [`#orbita-brasa`](https://ismeduza.github.io/IsMeduza/avatar/#orbita-brasa).

## Usarlo en local

```sh
git clone https://github.com/IsMeduza/IsMeduza.git
cd IsMeduza/avatar
python3 -m http.server
```

Abre `http://localhost:8000`. También funciona abriendo `index.html` directamente.

## Cómo está hecho

Todo está en [`index.html`](index.html):

- `PALS`: las paletas, seis colores cada una
- `STY`: los estilos, un trozo de GLSL cada uno
- `sfx` y `TIMBRE`: los sonidos y el timbre de cada estilo
- `step`: la física

Para añadir un estilo o una paleta, mira la [guía para contribuir](../.github/CONTRIBUTING.md).

## Licencia

El código tiene licencia [MIT](../LICENSE): úsalo, cámbialo y compártelo conservando el aviso. La licencia no cubre la foto, los textos personales de Max Sánchez ni la marca Webnou.
