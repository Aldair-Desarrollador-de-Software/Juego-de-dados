# 🎲 Juego de Dados

Juego web para dos jugadores: cada uno obtiene un dado al azar y gana el número más alto. Construido con HTML, CSS y JavaScript puro.

**[Jugar en línea](https://aldair-desarrollador-de-software.github.io/Juego-de-dados/)**

<img width="1366" height="768" alt="Captura del juego" src="https://github.com/user-attachments/assets/cba8c102-aa4e-4d97-b6c8-cbaae7c18896" />

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Instalación](#instalación)
- [Cómo jugar](#cómo-jugar)
- [Cómo funciona](#cómo-funciona)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Personalización](#personalización)
- [Despliegue](#despliegue)
- [Mejoras pendientes](#mejoras-pendientes)
- [Contribuir](#contribuir)
- [Autor](#autor)

## Características

- Partidas para dos jugadores en el mismo dispositivo.
- Tirada aleatoria de ambos dados con un solo clic.
- Anuncio automático del ganador o del empate.
- Funciona sin conexión a internet y sin dependencias.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura del juego |
| CSS3 | Diseño visual |
| JavaScript | Lógica de las tiradas y del resultado |

## Instalación

Solo necesitas un navegador web moderno.

```bash
git clone https://github.com/Aldair-Desarrollador-de-Software/Juego-de-dados.git
cd Juego-de-dados
```

También puedes descargar el proyecto desde **Code → Download ZIP** en GitHub y descomprimirlo.

Después haz doble clic en `index.html`. Las imágenes `dice1.png` a `dice6.png` deben permanecer en la misma carpeta.

## Cómo jugar

1. Abre el juego. Verás el mensaje **¡Lanza los Dados!**
2. Pulsa el botón **Jugar de nuevo** (también sirve para la primera tirada).
3. Se lanzan los dos dados a la vez.
4. Lee el resultado en la parte superior.

| Resultado | Mensaje |
|---|---|
| El jugador 1 saca un número mayor | El jugador 1 gana. |
| El jugador 2 saca un número mayor | Jugador 2 gana. |
| Ambos sacan el mismo número | ¡Empate! |

Cada tirada es independiente; el juego no lleva marcador.

## Cómo funciona

La función `lanzarDados()`, en `index.html`:

1. Genera un número del 1 al 6 para cada jugador con `Math.random()`.
2. Cambia la imagen de cada dado según el número obtenido.
3. Compara ambos valores y muestra el resultado.

Cada jugador tiene una probabilidad de 5/12 de ganar (≈ 41.7 %) y hay 1/6 de empate (≈ 16.7 %).

## Estructura del proyecto

```text
Juego-de-dados/
├── index.html          # Interfaz, estilos y lógica
├── dice1.png … dice6.png   # Caras del dado
├── dice game.png       # Imagen adicional, no la usa index.html
└── README.md           # Documentación
```

## Personalización

| Qué cambiar | Dónde (en `index.html`) |
|---|---|
| Color de fondo | `background-color` de `body` |
| Tamaño de los dados | Regla `.dice img` |
| Estilo del botón | Reglas `#boton` y `#boton:hover` |
| Nombres de los jugadores | Etiquetas `<p>` y mensajes dentro de `lanzarDados()` |
| Imágenes de los dados | Reemplaza los archivos `dice1.png` a `dice6.png` |

## Despliegue

Para publicar tu propia copia con GitHub Pages:

1. Haz un *fork* del repositorio.
2. Entra a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`, y guarda.

El sitio quedará disponible en `https://TU-USUARIO.github.io/Juego-de-dados/`.

## Mejoras pendientes

- [ ] Marcador acumulado.
- [ ] Animación al lanzar los dados.
- [ ] Nombres de jugadores configurables.
- [ ] Diseño adaptado a móviles.

## Contribuir

1. Haz un *fork* del proyecto.
2. Crea una rama: `git checkout -b mejora/nombre-de-la-mejora`
3. Guarda tus cambios: `git commit -m "Describe la mejora"`
4. Sube la rama: `git push origin mejora/nombre-de-la-mejora`
5. Abre un *Pull Request*.

## Autor

Desarrollado por [Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software).
