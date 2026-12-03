# El regalo robado 🎁

Baraja de cartas para jugar al regalo robado con un solo móvil: saca una carta, haz lo que dice y pasa el móvil. Los regalos se mueven en la mesa, con las manos; la pantalla no lleva la cuenta de nada.

Se publica en **https://j-gonzalezf.github.io/regalo-robado**.

## Cómo se juega

1. Los regalos, envueltos y numerados, en el centro.
2. **Sortear regalos** (opcional): escribe los nombres y a cada uno le toca un número de regalo. También se puede sortear a mano.
3. **Empezar**: por turnos, cada uno toca la carta, la lee en voz alta, hace lo que dice y pasa el móvil.
4. Tras las vueltas elegidas (3 por defecto), todos abren a la vez.

## Cómo está hecho

- **Una sola página estática** (`index.html`): HTML, CSS y JavaScript sin dependencias. GitHub Pages la publica tal cual desde `main`.
- **Las cartas** están en el array `CARTAS`. Solo mueven regalos, sin retos. `{n}` se sustituye por un número de regalo al azar.
- **El mazo** tiene jugadores × vueltas cartas. Si hacen falta más que las que hay, se vuelve a barajar sin repetir dos seguidas.

Es un juego **temporal** para una quedada de diciembre de 2026.
