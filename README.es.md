# Canal sin rostro con radar

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Tu canal sin rostro](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

> Puedes tener un canal sin mostrar tu rostro. Lo que lo hace crecer es el tema adecuado, no la cÃ¡mara.

## QuÃ© es

Mucha gente quiere tener un canal sobre IA, pero no quiere aparecer. En nuestro radar de YouTube, lo que mÃ¡s impulsÃ³ las vistas fue el tema, no quiÃ©n aparece. El **canal sin rostro con radar** es un mÃ©todo de 5 etapas y un kit gratis: lee el radar de lo que estÃ¡ en auge, separa los temas en los que canales pequeÃ±os y medianos rompieron la burbuja y sugiere ideas con los nÃºmeros y un formato sin rostro para cada una. Necesitas una computadora con Python y el radar [youtube-bombando](https://linnoff88-dev.github.io/ (tambiÃ©n gratis). No hay promesa de dinero ni de vistas: el radar muestra una oportunidad.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

ðŸŽ¬ Video (en portuguÃ©s): https://www.youtube.com/watch?v=HqBKgxhUHak Â· Short: https://youtube.com/shorts/LQY5YGVvTHE

**Sin promesa de dinero ni de vistas.** El radar seÃ±ala una oportunidad. No prueba que el tema haya causado el resultado ni garantiza que se repita.

## InstalaciÃ³n

Ten Git y Python 3.10 o una versiÃ³n mÃ¡s reciente. Solo usamos la biblioteca estÃ¡ndar: nada de pip, claves ni llamadas a API. El kit lee un archivo local.

```bash
git clone https://github.com/linnoff88-dev/canal-sem-rosto
cd canal-sem-rosto
python3 --version
```

## Uso en 3 comandos

DespuÃ©s de entrar en la carpeta:

```bash
python3 pautas.py exemplos/dados-sintetico.json
python3 checa_sem_fonte.py exemplos/dados-sintetico.json saida/pautas.md saida/pautas.json
python3 -m unittest discover -s tests
```

El ejemplo es completamente inventado. Abre `saida/pautas.md` para leerlo; `saida/pautas.json` contiene los mismos datos estructurados. Los nÃºmeros del JSON son numÃ©ricos; en el texto usan coma decimal y punto de miles.

Para usar tu radar:

```bash
python3 pautas.py
# O indica dÃ³nde guardaste el archivo:
python3 pautas.py /caminho/dados.json --saida saida --n 10 --piso-views 1000 --fator 3 --amostra 5
```

El radar guarda el archivo en `painel/dados.json`, dentro de su carpeta. Si no indicas una ruta, el kit busca en la carpeta contigua (`../youtube-bombando/painel/dados.json`), en `~/projetos/youtube-bombando/painel/dados.json` y en `~/youtube-bombando/painel/dados.json`. Si no lo encuentra, indica dÃ³nde buscÃ³ y termina con el cÃ³digo 2. Genera o descarga los datos siguiendo la [guÃ­a del radar](https://linnoff88-dev.github.io/ MantÃ©n los datos reales fuera del repositorio.

## CÃ³mo funciona el filtro

- CategorÃ­a: Contenido o Contenido + quiÃ©n habla.
- TamaÃ±o: pequeÃ±o o mediano. Si falta el tamaÃ±o o el canal es grande, no se incluye.
- Factor del canal de al menos 3Ã—, al menos 1.000 vistas y una muestra de al menos 5 videos.
- Tema: el mismo nicho y tema deben aparecer en al menos 2 canales distintos.

El factor compara un video con la mediana de los videos recientes del propio canal. La mediana es el valor central de la lista ordenada. AsÃ­, un canal grande no gana solo por tener ya una audiencia.

El tÃ­tulo solo sirve para encontrar un tema en `temas.json`. Edita las etiquetas y las palabras con cuidado: usa temas, nunca nombres de fuentes. La comparaciÃ³n ignora tildes y mayÃºsculas y respeta las palabras completas. Si coinciden varios temas, gana el primero; los temas con `evitar_sem_rosto` tienen prioridad y quedan fuera del mÃ©todo. Si no hay coincidencias, el tema serÃ¡ Â«general del nichoÂ». Un video en dos nichos cuenta en ambos; no sumes los temas como si fueran videos Ãºnicos.

Orden: mÃ¡s canales, mayor factor mediano y mÃ¡s vistas sumadas. En caso de empate, los temas se ordenan alfabÃ©ticamente. El lÃ­mite `--n` no se completa con seÃ±ales dÃ©biles. Un solo canal queda en `sinais_fracos`; sin identidad de canal tampoco se forma un tema. El identificador del canal tiene prioridad; el nombre sirve como alternativa. Cuando hay un Ãºnico ID conocido para ese nombre, los registros se agrupan. Cada registro de video de la entrada cuenta una vez en cada nicho: usa una exportaciÃ³n sin videos duplicados.

DuraciÃ³n: corto, menos de 8 minutos; mediano, de 8 a 20; largo, mÃ¡s de 20 hasta 60; maratÃ³n, mÃ¡s de 60. Si falta la duraciÃ³n, se muestra como Â«sin duraciÃ³nÂ». En caso de empate en el rango mÃ¡s comÃºn, se usa este orden, con el rango desconocido al final. El peso del contenido usa el porcentaje proporcionado por el radar, sin recalcularlo ni inferir una causa.

## Las 5 etapas

1. [Elegir el tema](metodo/1-escolher-assunto.md).
2. [Escribir un guion con gancho](metodo/2-roteiro-com-gancho.md).
3. [Producir sin mostrar el rostro y con autorÃ­a](metodo/3-producao-sem-rosto.md).
4. [Publicar](metodo/4-publicar.md).
5. [Volver a medir](metodo/5-medir-no-radar.md).

Consulta el [mÃ©todo completo](metodo/README.md) y las [reglas de YouTube verificadas el 13/11/2026](metodo/regras-youtube.md).

## El proceso, de principio a fin

1. ðŸ§  **TÃº:** elige un tema amplio y genera/descarga `dados.json` en la herramienta del [radar](https://linnoff88-dev.github.io/
2. âš™ï¸ **Script:** ejecuta `python3 pautas.py /caminho/dados.json`. Lee los nÃºmeros en `saida/pautas.md`.
3. ðŸ§  **TÃº:** elige un tema con al menos dos canales. Escribe un problema, una promesa y una prueba propia en tu editor de texto. Sigue [el guion](metodo/2-roteiro-com-gancho.md).
4. ðŸ§  **TÃº:** graba la pantalla o dibuja un diagrama, haz la prueba y explÃ­calo con tu narraciÃ³n o escritura. Usa tu grabador de pantalla y editor de video.
5. âš™ï¸ **Script:** antes de compartir los textos, ejecuta `python3 checa_sem_fonte.py /caminho/dados.json saida/pautas.md saida/pautas.json /caminho/roteiro.txt`.
6. ðŸ§  **TÃº:** revisa el tÃ­tulo y la miniatura en YouTube Studio y publica con una frecuencia sostenible.
7. ðŸ§  **TÃº:** siete dÃ­as despuÃ©s, incluye tu canal/tema en el radar y genera otra exportaciÃ³n.
8. âš™ï¸ **Script:** ejecuta `python3 pautas.py /caminho/dados-novos.json --saida saida/rodada-2`. ðŸ§  **TÃº:** compara el video con lo habitual en tu canal y decide el siguiente tema.

## Las fuentes son privadas

Los informes pÃºblicos no incluyen tÃ­tulos, canales, personas, descripciones, ID ni enlaces a videos. La terminal solo muestra un resumen y los filtros. El archivo de entrada permanece en tu computadora.

```bash
python3 pautas.py /caminho/dados.json --detalhes
```

Solo esta opciÃ³n guarda tÃ­tulos y canales en `saida/detalhes-PRIVADO.md`, con permisos de lectura y escritura Ãºnicamente para el dueÃ±o. **No publiques este archivo.** Sirve para tu estudio. Incluye los grupos que pasaron el filtro de video, incluso las seÃ±ales dÃ©biles y los temas excluidos. Una ejecuciÃ³n posterior sin la opciÃ³n no borra el archivo privado anterior; la terminal avisa si aÃºn existe.

El verificador busca cadenas completas, ignorando mayÃºsculas, en `.md`, `.json`, `.html`, `.txt`, `.py`, `.yaml` y `.srt`. Recorre las carpetas de forma recursiva; ignora `.git`, los enlaces simbÃ³licos y los archivos llamados `detalhes-PRIVADO.md`. Ignora los tÃ©rminos de menos de 5 caracteres y las palabras comunes del diccionario/listas de palabras vacÃ­as. No reconoce parÃ¡frasis ni sustituye tu revisiÃ³n. CÃ³digo 0: limpio; 1: encontrÃ³ una fuente, con el texto oculto; 2: error de lectura. Al revisar todo el repositorio, se seÃ±alarÃ¡ la propia entrada sintÃ©tica: contiene fuentes inventadas a propÃ³sito. Revisa los archivos que pretendes publicar.

## Ejemplo y mantenimiento

[Consulta el informe sintÃ©tico](exemplos/pautas-exemplo.md). Para volver a generarlo:

```bash
python3 pautas.py exemplos/dados-sintetico.json --saida saida/exemplo
cp saida/exemplo/pautas.md exemplos/pautas-exemplo.md
python3 checa_sem_fonte.py exemplos/dados-sintetico.json exemplos/pautas-exemplo.md
python3 -m unittest discover -s tests
```

## Licencia

[MIT](LICENSE), linnoff88-dev, 2026. VersiÃ³n [1.0.0](VERSION).
