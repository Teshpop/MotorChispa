# Motor Chispa

Un mini motor gráfico en el navegador para enseñar **cómo funciona un motor de videojuegos** (Unity, Unreal, Roblox…) a personas que nunca han programado ni hecho arte 3D.

Tiene las mismas partes que un motor real:

| Panel | Qué hace | En un motor real |
|---|---|---|
| **Objetos** | Lista de todo lo que hay en la escena (+ Agregar) | Hierarchy / Outliner |
| **Escena 3D** | Clic para seleccionar, arrastrar para mirar | Viewport |
| **Propiedades** | Cambiar textura, color, tamaño… con botones | Inspector / Details |
| **Código** | Consola con pseudocódigo sencillo | Scripts |
| **▶ Jugar / ■ Detener** | Edición vs. juego en marcha | Play Mode |

Cada cambio hecho con botones **escribe su línea de código** en la consola: artistas y programadores ven que es lo mismo.

## Pseudocódigo

```
mundo.alambre = verdadero      mundo.luz = "noche"
mundo.gravedad = 4             caja.textura = "lava"
caja.color = "azul"            pelota.rebote = 1
chispa.cara = "feliz"          enemigo.activo = falso
crear enemigo                  borrar caja2
ayuda                          ayuda caja
jugar   detener   reiniciar
```

También acepta inglés (`box.texture = "lava"`, `world.wireframe = true`).

**Objetos que se pueden crear:** caja, torre, pelota, gema, enemigo.
**Texturas:** cuadros, madera, ladrillo, pasto, piedra, lava, agua, metal, ninguna (y "Subir mi imagen").
**Colores:** blanco, negro, gris, rojo, naranja, amarillo, verde, menta, azul, morado, rosa, café.

## Misiones

1. Todo son triángulos (`mundo.alambre`)
2. Vístelo (texturas)
3. La luz (`mundo.luz`)
4. La física: atrapa la gema de la torre
5. Las reglas: apaga al enemigo y crea algo nuevo
6. Bonus: dale personalidad a Chispa

## Páginas

- `/` — Motor Chispa
- `/chispa` — Visor 3D de Chispa, la mascota (animaciones, caras, triángulos y piezas separadas)
- `/presentacion` — Presentación interactiva en 3D para la parte teórica del taller: Chispa reacciona a cada botón. Teclas: ← → avanzar, F pantalla completa, M música (lofi generada con ElevenLabs).

## Tecnología

HTML + JavaScript puro con [Three.js r128](https://threejs.org/) desde CDN. Sin dependencias ni paso de compilación: es un sitio estático.

## Correr en local

```bash
npx serve .
```

## Publicar en Vercel

Importa el repositorio en [vercel.com/new](https://vercel.com/new) con el preset **Other** (sin build command ni output directory), o desde la terminal:

```bash
npx vercel --prod
```
