# Luna interactiva

Experimento aparte de **Mi Mundo Nix**: una luna que se mueve con el dedo y una
rueda del año ordenada por estaciones. Si gusta, se lleva a `luna.html` de la web.

## Qué hace

- **Luna**: arrastra la luna a izquierda o derecha (10 px = 1 día), o usa los
  botones y las flechas del teclado. Muestra fase, % iluminada, edad y la
  próxima llena y nueva. Debajo, el mes lunar entero en mini lunas.
- **Rueda del año**: los 8 sabbats agrupados por estación (cada estación =
  su fiesta del Sol + su fiesta del fuego), "estás aquí" con barra de camino,
  meses alrededor y la luna de ese día en el centro. Arrastra el sol de la
  rueda para viajar por el año. Tocar un sabbat abre su ficha con ciencia,
  la luna de ese día y la tradición.
- Hemisferio norte o sur (se adivina por la zona horaria) y español o inglés.

## Por qué es ligero

- Un solo archivo, `index.html`, unos 37 KB. Sin librerías ni CDN.
- Fórmulas cortas de Meeus en lugar de Astronomy Engine (116 KB).
  Comparado con Astronomy Engine en 400 fechas de 2024 a 2028: fases con
  menos de 35 minutos de error y sabbats con menos de 15 minutos.

## Probarlo

Abre `index.html` en el navegador (doble clic). No necesita servidor.

## Capturas

![Ordenador](capturas/captura-ordenador.png)

![Movil](capturas/captura-movil.png)
