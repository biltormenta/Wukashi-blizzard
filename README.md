# Wukashi-blizzard

Evento de nieve ("el mundo se congela") para el juego, en un solo archivo cargable desde Adonis.

## Cargar

Pegar en la barra de comandos de Adonis (no en el chat de Roblox):

```
:s loadstring(game:GetService("HttpService"):GetAsync("https://raw.githubusercontent.com/biltormenta/Wukashi-blizzard/7dc60d7edb93dfabfe131937b683809ea720c954/blizzard.lua"))()
```

Requisitos: peticiones HTTP activas en el juego y `loadstring` disponible dentro del `:s`.
Al terminar muestra un cuadro con cuantos trozos cargaron y si el panel Boom UI y la camara se enviaron.

## Usar

`-boom [x y z]` en el chat o el boton EJECUTAR del panel Boom UI. Detener: `-boomstop` / `-boomrestore`.

## Seguridad

- Enlazar SIEMPRE a un commit concreto (como arriba), nunca a `main`: asi el contenido no puede cambiar sin que se cambie el comando.
- No poner tokens ni contrasenas en el comando ni en el archivo.
- Quien controle este repositorio puede ejecutar codigo en el servidor que cargue el enlace.

`blizzard.lua` es un archivo generado: no se edita a mano.
