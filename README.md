# Canal sem rosto com radar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Seu canal sem rosto](guia/assets/banner.jpg)](https://inematds.github.io/canal-sem-rosto/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

> VocÃª pode ter um canal sem mostrar o rosto. O que faz ele crescer Ã© o assunto certo, nÃ£o a cÃ¢mera.

## O que Ã©

Muita gente quer ter um canal sobre IA, mas nÃ£o quer aparecer. No nosso radar do YouTube, o que mais puxou as views foi o assunto, nÃ£o quem aparece. O **canal sem rosto com radar** Ã© um mÃ©todo em 5 etapas e um kit grÃ¡tis: ele lÃª o radar do que estÃ¡ bombando, separa os assuntos em que canais pequenos e mÃ©dios furaram a bolha e sugere pautas com os nÃºmeros e um formato sem rosto para cada uma. VocÃª precisa de um computador com Python e do radar [youtube-bombando](https://inematds.github.io/youtube-bombando/guia/) (tambÃ©m grÃ¡tis). NÃ£o hÃ¡ promessa de dinheiro nem de views: o radar mostra uma chance.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/canal-sem-rosto/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=HqBKgxhUHak Â· Short: https://youtube.com/shorts/LQY5YGVvTHE

**Sem promessa de dinheiro ou views.** O radar aponta uma chance. NÃ£o prova que o assunto causou o resultado, nem garante que ele se repita.

## InstalaÃ§Ã£o

Tenha Git e Python 3.10 ou mais recente. SÃ³ usamos a biblioteca padrÃ£o: nada de pip, chaves ou chamadas de API. O kit lÃª um arquivo local.

```bash
git clone https://github.com/inematds/canal-sem-rosto
cd canal-sem-rosto
python3 --version
```

## Uso em 3 comandos

Depois de entrar na pasta:

```bash
python3 pautas.py exemplos/dados-sintetico.json
python3 checa_sem_fonte.py exemplos/dados-sintetico.json saida/pautas.md saida/pautas.json
python3 -m unittest discover -s tests
```

O exemplo Ã© inteiramente inventado. Abra `saida/pautas.md` para ler; `saida/pautas.json` traz os mesmos dados estruturados. Os nÃºmeros no JSON sÃ£o numÃ©ricos; no texto usam vÃ­rgula decimal e ponto de milhar.

Para usar seu radar:

```bash
python3 pautas.py
# Ou indique onde salvou o arquivo:
python3 pautas.py /caminho/dados.json --saida saida --n 10 --piso-views 1000 --fator 3 --amostra 5
```

O radar grava o arquivo em `painel/dados.json`, dentro da pasta dele. Sem caminho, o kit procura na pasta ao lado (`../youtube-bombando/painel/dados.json`), em `~/projetos/youtube-bombando/painel/dados.json` e em `~/youtube-bombando/painel/dados.json`. Se nÃ£o achar, diz onde procurou e termina com cÃ³digo 2. Gere ou baixe os dados pelo [guia do radar](https://inematds.github.io/youtube-bombando/guia/). Mantenha dados reais fora do repositÃ³rio.

## Como o filtro funciona

- Categoria: ConteÃºdo ou ConteÃºdo + quem fala.
- Porte: pequeno ou mÃ©dio. Porte ausente e canal grande nÃ£o entram.
- Fator do canal de pelo menos 3Ã—, pelo menos 1.000 views e amostra de pelo menos 5 vÃ­deos.
- Pauta: o mesmo nicho e tema precisa aparecer em pelo menos 2 canais distintos.

O fator compara um vÃ­deo com a mediana dos vÃ­deos recentes do prÃ³prio canal. A mediana Ã© o valor do meio da lista ordenada. Assim, um canal grande nÃ£o ganha apenas por jÃ¡ ter pÃºblico.

O tÃ­tulo sÃ³ serve para encontrar um tema em `temas.json`. Edite os rÃ³tulos e as palavras com cuidado: use assuntos, nunca nomes de fontes. A comparaÃ§Ã£o ignora acentos e maiÃºsculas e respeita palavras inteiras. Se vÃ¡rios temas casarem, o primeiro vence; temas com `evitar_sem_rosto` tÃªm prioridade e ficam fora do mÃ©todo. Sem casamento, o tema Ã© â€œgeral do nichoâ€. Um vÃ­deo em dois nichos conta nos dois; nÃ£o some as pautas como se fossem vÃ­deos Ãºnicos.

OrdenaÃ§Ã£o: mais canais, maior fator mediano e mais views somadas. Empates usam o assunto em ordem alfabÃ©tica. O limite `--n` nÃ£o Ã© preenchido com sinais fracos. Um Ãºnico canal fica em `sinais_fracos`; sem identidade de canal tambÃ©m nÃ£o se forma uma pauta. O identificador do canal tem prioridade; o nome serve de alternativa. Quando hÃ¡ um Ãºnico ID conhecido para esse nome, os registros sÃ£o reunidos. Cada registro de vÃ­deo da entrada conta uma vez em cada nicho: use uma exportaÃ§Ã£o sem vÃ­deos duplicados.

DuraÃ§Ã£o: curto abaixo de 8 minutos; mÃ©dio de 8 atÃ© 20; longo acima de 20 atÃ© 60; maratona acima de 60. AusÃªncia de duraÃ§Ã£o Ã© mostrada como â€œsem duraÃ§Ã£oâ€. Empates na faixa mais comum usam essa ordem, com a faixa desconhecida por Ãºltimo. O peso do conteÃºdo usa o percentual fornecido pelo radar, sem recalcular nem inferir uma causa.

## As 5 etapas

1. [Escolher o assunto](metodo/1-escolher-assunto.md).
2. [Escrever um roteiro com gancho](metodo/2-roteiro-com-gancho.md).
3. [Produzir sem rosto com autoria](metodo/3-producao-sem-rosto.md).
4. [Publicar](metodo/4-publicar.md).
5. [Medir de novo](metodo/5-medir-no-radar.md).

Veja o [mÃ©todo completo](metodo/README.md) e as [regras do YouTube conferidas em 13/11/2026](metodo/regras-youtube.md).

## O processo, do inÃ­cio ao fim

1. ðŸ§  **VocÃª:** escolha um assunto amplo e gere/baixe `dados.json` na ferramenta do [radar](https://inematds.github.io/youtube-bombando/guia/).
2. âš™ï¸ **Script:** execute `python3 pautas.py /caminho/dados.json`. Leia os nÃºmeros em `saida/pautas.md`.
3. ðŸ§  **VocÃª:** escolha uma pauta com pelo menos dois canais. Escreva uma dor, uma promessa e um teste prÃ³prio no seu editor de texto. Siga [o roteiro](metodo/2-roteiro-com-gancho.md).
4. ðŸ§  **VocÃª:** grave a tela ou desenhe um diagrama, faÃ§a o teste e explique com sua narraÃ§Ã£o ou escrita. Use seu gravador de tela e editor de vÃ­deo.
5. âš™ï¸ **Script:** antes de compartilhar os textos, rode `python3 checa_sem_fonte.py /caminho/dados.json saida/pautas.md saida/pautas.json /caminho/roteiro.txt`.
6. ðŸ§  **VocÃª:** revise tÃ­tulo e miniatura no YouTube Studio e publique numa frequÃªncia sustentÃ¡vel.
7. ðŸ§  **VocÃª:** sete dias depois, inclua seu canal/assunto no radar e gere outra exportaÃ§Ã£o.
8. âš™ï¸ **Script:** rode `python3 pautas.py /caminho/dados-novos.json --saida saida/rodada-2`. ðŸ§  **VocÃª:** compare o vÃ­deo com o normal do seu canal e decida o prÃ³ximo assunto.

## Fontes ficam privadas

Os relatÃ³rios pÃºblicos nÃ£o trazem tÃ­tulos, canais, pessoas, descriÃ§Ãµes, IDs nem links de vÃ­deos. O terminal traz apenas um resumo e os filtros. O arquivo de entrada permanece no seu computador.

```bash
python3 pautas.py /caminho/dados.json --detalhes
```

SÃ³ essa opÃ§Ã£o grava tÃ­tulos e canais em `saida/detalhes-PRIVADO.md`, com permissÃ£o de leitura/escrita apenas para o dono. **NÃ£o publique este arquivo.** Ele serve ao seu estudo. Inclui os grupos que passaram no filtro de vÃ­deo, inclusive sinais fracos e temas excluÃ­dos. Uma execuÃ§Ã£o posterior sem a opÃ§Ã£o nÃ£o apaga o arquivo privado anterior; o terminal avisa se ele ainda existe.

O verificador procura strings inteiras, ignorando maiÃºsculas, em `.md`, `.json`, `.html`, `.txt`, `.py`, `.yaml` e `.srt`. Pastas sÃ£o percorridas recursivamente; `.git`, links simbÃ³licos e arquivos chamados `detalhes-PRIVADO.md` sÃ£o ignorados. Termos com menos de 5 caracteres e palavras comuns do dicionÃ¡rio/stopwords sÃ£o ignorados. Ele nÃ£o reconhece parÃ¡frases nem substitui sua revisÃ£o. CÃ³digo 0: limpo; 1: encontrou fonte, com texto mascarado; 2: erro de leitura. Ao checar o repositÃ³rio inteiro, a prÃ³pria entrada sintÃ©tica serÃ¡ apontada: ela contÃ©m as fontes inventadas de propÃ³sito. Confira os arquivos que pretende publicar.

## Exemplo e manutenÃ§Ã£o

[Veja o relatÃ³rio sintÃ©tico](exemplos/pautas-exemplo.md). Para regenerÃ¡-lo:

```bash
python3 pautas.py exemplos/dados-sintetico.json --saida saida/exemplo
cp saida/exemplo/pautas.md exemplos/pautas-exemplo.md
python3 checa_sem_fonte.py exemplos/dados-sintetico.json exemplos/pautas-exemplo.md
python3 -m unittest discover -s tests
```

## LicenÃ§a

[MIT](LICENSE), inematds, 2026. VersÃ£o [1.0.0](VERSION).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>