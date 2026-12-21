# Contribuir

Se aceptan estilos, paletas, sonidos y arreglos para [el avatar](../avatar/README.md).

1. Haz un fork y crea una rama.
2. Edita `avatar/index.html`. No hay nada que instalar ni compilar.
3. Pruébalo en el navegador, con la consola abierta por si falla el shader.
4. Abre un pull request con una captura.

## Añadir una paleta

Una línea en `PALS`: identificador, nombre y seis colores sin `#`.

```js
['menta','Menta','04302b 0fa47f 6fe3bd effdf6 ffd166 ff7a9a'],
```

El orden es: oscuro, principal, medio, claro, acento y segundo acento. El oscuro y el claro son también el fondo y el texto del panel, así que necesitan buen contraste.

## Añadir un estilo

Una entrada en `STY`: identificador, nombre, cantidad de grano y una función GLSL `img` que devuelve el color de cada punto.

```js
['liso','Liso',.004,`vec3 img(vec2 p){
  vec3 c=P4;
  c=mix(c,P1,S(bd(p)));
  return mix(c,P3,S(hd(p)));
}`],
```

`p` va de 0 a 400, con la `y` hacia abajo. Tienes a mano:

| Nombre | Qué es |
|---|---|
| `hd(p)`, `bd(p)` | Distancia al borde de la cabeza y del cuerpo, negativa dentro |
| `hl(p)`, `bl(p)` | Coordenadas propias de la cabeza y del cuerpo |
| `S(d)` | Convierte una distancia en un borde suave |
| `P0` a `P5` | Los colores de la paleta |
| `vn(p)`, `fb(p)` | Ruido suave y ruido con detalle |
| `T`, `M`, `Q`, `seed` | Tiempo, mirada, puntero y semilla |

Usa siempre `P0` a `P5`, sin colores fijos, para que funcione con todas las paletas. El identificador va en minúsculas, sin acentos ni guiones. Si quieres otro timbre, añádelo a `TIMBRE`.

Al contribuir aceptas que tu código se publique con licencia [MIT](../LICENSE).
