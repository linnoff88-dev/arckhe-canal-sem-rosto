ï»¿# Canal sin rostro con radar

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![Tu canal sin rostro](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-canal-sem-rosto/

> Puedes tener un canal sin mostrar tu rostro. Lo que lo hace crecer es el tema adecuado, no la cêÂ¡mara.

## QuêÂ© es

Mucha gente quiere tener un canal sobre IA, pero no quiere aparecer. En nuestro radar de YouTube, lo que mêÂ¡s impulsêÂ³ las vistas fue el tema, no quiêÂ©n aparece. El **canal sin rostro con radar** es un mêÂ©todo de 5 etapas y un kit gratis: lee el radar de lo que estêÂ¡ en auge, separa los temas en los que canales pequeêÂ±os y medianos rompieron la burbuja y sugiere ideas con los nêÂºmeros y un formato sin rostro para cada una. Necesitas una computadora con Python y el radar [youtube-bombando](https://linnoff88-dev.github.io/arckhe-canal-sem-rosto/ (tambiêÂ©n gratis). No hay promesa de dinero ni de vistas: el radar muestra una oportunidad.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-canal-sem-rosto/

ê°Å¸Å½Â¬ Video (en portuguêÂ©s): https://www.youtube.com/watch?v=HqBKgxhUHak êÂ· Short: https://youtube.com/shorts/LQY5YGVvTHE

**Sin promesa de dinero ni de vistas.** El radar seêÂ±ala una oportunidad. No prueba que el tema haya causado el resultado ni garantiza que se repita.

## InstalaciêÂ³n

Ten Git y Python 3.10 o una versiêÂ³n mêÂ¡s reciente. Solo usamos la biblioteca estêÂ¡ndar: nada de pip, claves ni llamadas a API. El kit lee un archivo local.

```bash
git clone https://github.com/linnoff88-dev/arckhe-canal-sem-rosto
cd canal-sem-rosto
python3 --version
```

## Uso en 3 comandos

DespuêÂ©s de entrar en la carpeta:

```bash
python3 pautas.py exemplos/dados-sintetico.json
python3 checa_sem_fonte.py exemplos/dados-sintetico.json saida/pautas.md saida/pautas.json
python3 -m unittest discover -s tests
```

El ejemplo es completamente inventado. Abre `saida/pautas.md` para leerlo; `saida/pautas.json` contiene los mismos datos estructurados. Los nêÂºmeros del JSON son numêÂ©ricos; en el texto usan coma decimal y punto de miles.

Para usar tu radar:

```bash
python3 pautas.py
# O indica dêÂ³nde guardaste el archivo:
python3 pautas.py /caminho/dados.json --saida saida --n 10 --piso-views 1000 --fator 3 --amostra 5
```

El radar guarda el archivo en `painel/dados.json`, dentro de su carpeta. Si no indicas una ruta, el kit busca en la carpeta contigua (`../youtube-bombando/painel/dados.json`), en `~/projetos/youtube-bombando/painel/dados.json` y en `~/youtube-bombando/painel/dados.json`. Si no lo encuentra, indica dêÂ³nde buscêÂ³ y termina con el cêÂ³digo 2. Genera o descarga los datos siguiendo la [guêÂ­a del radar](https://linnoff88-dev.github.io/arckhe-canal-sem-rosto/ MantêÂ©n los datos reales fuera del repositorio.

## CêÂ³mo funciona el filtro

- CategorêÂ­a: Contenido o Contenido + quiêÂ©n habla.
- TamaêÂ±o: pequeêÂ±o o mediano. Si falta el tamaêÂ±o o el canal es grande, no se incluye.
- Factor del canal de al menos 3êâ, al menos 1.000 vistas y una muestra de al menos 5 videos.
- Tema: el mismo nicho y tema deben aparecer en al menos 2 canales distintos.

El factor compara un video con la mediana de los videos recientes del propio canal. La mediana es el valor central de la lista ordenada. AsêÂ­, un canal grande no gana solo por tener ya una audiencia.

El têÂ­tulo solo sirve para encontrar un tema en `temas.json`. Edita las etiquetas y las palabras con cuidado: usa temas, nunca nombres de fuentes. La comparaciêÂ³n ignora tildes y mayêÂºsculas y respeta las palabras completas. Si coinciden varios temas, gana el primero; los temas con `evitar_sem_rosto` tienen prioridad y quedan fuera del mêÂ©todo. Si no hay coincidencias, el tema serêÂ¡ êÂ«general del nichoêÂ». Un video en dos nichos cuenta en ambos; no sumes los temas como si fueran videos êÂºnicos.

Orden: mêÂ¡s canales, mayor factor mediano y mêÂ¡s vistas sumadas. En caso de empate, los temas se ordenan alfabêÂ©ticamente. El lêÂ­mite `--n` no se completa con seêÂ±ales dêÂ©biles. Un solo canal queda en `sinais_fracos`; sin identidad de canal tampoco se forma un tema. El identificador del canal tiene prioridad; el nombre sirve como alternativa. Cuando hay un êÂºnico ID conocido para ese nombre, los registros se agrupan. Cada registro de video de la entrada cuenta una vez en cada nicho: usa una exportaciêÂ³n sin videos duplicados.

DuraciêÂ³n: corto, menos de 8 minutos; mediano, de 8 a 20; largo, mêÂ¡s de 20 hasta 60; maratêÂ³n, mêÂ¡s de 60. Si falta la duraciêÂ³n, se muestra como êÂ«sin duraciêÂ³nêÂ». En caso de empate en el rango mêÂ¡s comêÂºn, se usa este orden, con el rango desconocido al final. El peso del contenido usa el porcentaje proporcionado por el radar, sin recalcularlo ni inferir una causa.

## Las 5 etapas

1. [Elegir el tema](metodo/1-escolher-assunto.md).
2. [Escribir un guion con gancho](metodo/2-roteiro-com-gancho.md).
3. [Producir sin mostrar el rostro y con autorêÂ­a](metodo/3-producao-sem-rosto.md).
4. [Publicar](metodo/4-publicar.md).
5. [Volver a medir](metodo/5-medir-no-radar.md).

Consulta el [mêÂ©todo completo](metodo/README.md) y las [reglas de YouTube verificadas el 13/11/2026](metodo/regras-youtube.md).

## El proceso, de principio a fin

1. ê°Å¸Â§Â  **TêÂº:** elige un tema amplio y genera/descarga `dados.json` en la herramienta del [radar](https://linnoff88-dev.github.io/arckhe-canal-sem-rosto/
2. ê¢Å¡â¢ê¯Â¸Â **Script:** ejecuta `python3 pautas.py /caminho/dados.json`. Lee los nêÂºmeros en `saida/pautas.md`.
3. ê°Å¸Â§Â  **TêÂº:** elige un tema con al menos dos canales. Escribe un problema, una promesa y una prueba propia en tu editor de texto. Sigue [el guion](metodo/2-roteiro-com-gancho.md).
4. ê°Å¸Â§Â  **TêÂº:** graba la pantalla o dibuja un diagrama, haz la prueba y explêÂ­calo con tu narraciêÂ³n o escritura. Usa tu grabador de pantalla y editor de video.
5. ê¢Å¡â¢ê¯Â¸Â **Script:** antes de compartir los textos, ejecuta `python3 checa_sem_fonte.py /caminho/dados.json saida/pautas.md saida/pautas.json /caminho/roteiro.txt`.
6. ê°Å¸Â§Â  **TêÂº:** revisa el têÂ­tulo y la miniatura en YouTube Studio y publica con una frecuencia sostenible.
7. ê°Å¸Â§Â  **TêÂº:** siete dêÂ­as despuêÂ©s, incluye tu canal/tema en el radar y genera otra exportaciêÂ³n.
8. ê¢Å¡â¢ê¯Â¸Â **Script:** ejecuta `python3 pautas.py /caminho/dados-novos.json --saida saida/rodada-2`. ê°Å¸Â§Â  **TêÂº:** compara el video con lo habitual en tu canal y decide el siguiente tema.

## Las fuentes son privadas

Los informes pêÂºblicos no incluyen têÂ­tulos, canales, personas, descripciones, ID ni enlaces a videos. La terminal solo muestra un resumen y los filtros. El archivo de entrada permanece en tu computadora.

```bash
python3 pautas.py /caminho/dados.json --detalhes
```

Solo esta opciêÂ³n guarda têÂ­tulos y canales en `saida/detalhes-PRIVADO.md`, con permisos de lectura y escritura êÂºnicamente para el dueêÂ±o. **No publiques este archivo.** Sirve para tu estudio. Incluye los grupos que pasaron el filtro de video, incluso las seêÂ±ales dêÂ©biles y los temas excluidos. Una ejecuciêÂ³n posterior sin la opciêÂ³n no borra el archivo privado anterior; la terminal avisa si aêÂºn existe.

El verificador busca cadenas completas, ignorando mayêÂºsculas, en `.md`, `.json`, `.html`, `.txt`, `.py`, `.yaml` y `.srt`. Recorre las carpetas de forma recursiva; ignora `.git`, los enlaces simbêÂ³licos y los archivos llamados `detalhes-PRIVADO.md`. Ignora los têÂ©rminos de menos de 5 caracteres y las palabras comunes del diccionario/listas de palabras vacêÂ­as. No reconoce parêÂ¡frasis ni sustituye tu revisiêÂ³n. CêÂ³digo 0: limpio; 1: encontrêÂ³ una fuente, con el texto oculto; 2: error de lectura. Al revisar todo el repositorio, se seêÂ±alarêÂ¡ la propia entrada sintêÂ©tica: contiene fuentes inventadas a propêÂ³sito. Revisa los archivos que pretendes publicar.

## Ejemplo y mantenimiento

[Consulta el informe sintêÂ©tico](exemplos/pautas-exemplo.md). Para volver a generarlo:

```bash
python3 pautas.py exemplos/dados-sintetico.json --saida saida/exemplo
cp saida/exemplo/pautas.md exemplos/pautas-exemplo.md
python3 checa_sem_fonte.py exemplos/dados-sintetico.json exemplos/pautas-exemplo.md
python3 -m unittest discover -s tests
```

## Licencia

[MIT](LICENSE), linnoff88-dev, 2026. VersiêÂ³n [1.0.0](VERSION).
