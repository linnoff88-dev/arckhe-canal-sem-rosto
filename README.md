ï»¿# Canal sem rosto com radar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Seu canal sem rosto](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

> VocêÂª pode ter um canal sem mostrar o rosto. O que faz ele crescer êÂ© o assunto certo, nêÂ£o a cêÂ¢mera.

## O que êÂ©

Muita gente quer ter um canal sobre IA, mas nêÂ£o quer aparecer. No nosso radar do YouTube, o que mais puxou as views foi o assunto, nêÂ£o quem aparece. O **canal sem rosto com radar** êÂ© um mêÂ©todo em 5 etapas e um kit grêÂ¡tis: ele lêÂª o radar do que estêÂ¡ bombando, separa os assuntos em que canais pequenos e mêÂ©dios furaram a bolha e sugere pautas com os nêÂºmeros e um formato sem rosto para cada uma. VocêÂª precisa de um computador com Python e do radar [youtube-bombando](https://linnoff88-dev.github.io/ (tambêÂ©m grêÂ¡tis). NêÂ£o hêÂ¡ promessa de dinheiro nem de views: o radar mostra uma chance.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=HqBKgxhUHak êÂ· Short: https://youtube.com/shorts/LQY5YGVvTHE

**Sem promessa de dinheiro ou views.** O radar aponta uma chance. NêÂ£o prova que o assunto causou o resultado, nem garante que ele se repita.

## InstalaêÂ§êÂ£o

Tenha Git e Python 3.10 ou mais recente. SêÂ³ usamos a biblioteca padrêÂ£o: nada de pip, chaves ou chamadas de API. O kit lêÂª um arquivo local.

```bash
git clone https://github.com/linnoff88-dev/canal-sem-rosto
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

O exemplo êÂ© inteiramente inventado. Abra `saida/pautas.md` para ler; `saida/pautas.json` traz os mesmos dados estruturados. Os nêÂºmeros no JSON sêÂ£o numêÂ©ricos; no texto usam vêÂ­rgula decimal e ponto de milhar.

Para usar seu radar:

```bash
python3 pautas.py
# Ou indique onde salvou o arquivo:
python3 pautas.py /caminho/dados.json --saida saida --n 10 --piso-views 1000 --fator 3 --amostra 5
```

O radar grava o arquivo em `painel/dados.json`, dentro da pasta dele. Sem caminho, o kit procura na pasta ao lado (`../youtube-bombando/painel/dados.json`), em `~/projetos/youtube-bombando/painel/dados.json` e em `~/youtube-bombando/painel/dados.json`. Se nêÂ£o achar, diz onde procurou e termina com cêÂ³digo 2. Gere ou baixe os dados pelo [guia do radar](https://linnoff88-dev.github.io/ Mantenha dados reais fora do repositêÂ³rio.

## Como o filtro funciona

- Categoria: ConteêÂºdo ou ConteêÂºdo + quem fala.
- Porte: pequeno ou mêÂ©dio. Porte ausente e canal grande nêÂ£o entram.
- Fator do canal de pelo menos 3êâ, pelo menos 1.000 views e amostra de pelo menos 5 vêÂ­deos.
- Pauta: o mesmo nicho e tema precisa aparecer em pelo menos 2 canais distintos.

O fator compara um vêÂ­deo com a mediana dos vêÂ­deos recentes do prêÂ³prio canal. A mediana êÂ© o valor do meio da lista ordenada. Assim, um canal grande nêÂ£o ganha apenas por jêÂ¡ ter pêÂºblico.

O têÂ­tulo sêÂ³ serve para encontrar um tema em `temas.json`. Edite os rêÂ³tulos e as palavras com cuidado: use assuntos, nunca nomes de fontes. A comparaêÂ§êÂ£o ignora acentos e maiêÂºsculas e respeita palavras inteiras. Se vêÂ¡rios temas casarem, o primeiro vence; temas com `evitar_sem_rosto` têÂªm prioridade e ficam fora do mêÂ©todo. Sem casamento, o tema êÂ© ê¢â¬Ågeral do nichoê¢â¬Â. Um vêÂ­deo em dois nichos conta nos dois; nêÂ£o some as pautas como se fossem vêÂ­deos êÂºnicos.

OrdenaêÂ§êÂ£o: mais canais, maior fator mediano e mais views somadas. Empates usam o assunto em ordem alfabêÂ©tica. O limite `--n` nêÂ£o êÂ© preenchido com sinais fracos. Um êÂºnico canal fica em `sinais_fracos`; sem identidade de canal tambêÂ©m nêÂ£o se forma uma pauta. O identificador do canal tem prioridade; o nome serve de alternativa. Quando hêÂ¡ um êÂºnico ID conhecido para esse nome, os registros sêÂ£o reunidos. Cada registro de vêÂ­deo da entrada conta uma vez em cada nicho: use uma exportaêÂ§êÂ£o sem vêÂ­deos duplicados.

DuraêÂ§êÂ£o: curto abaixo de 8 minutos; mêÂ©dio de 8 atêÂ© 20; longo acima de 20 atêÂ© 60; maratona acima de 60. AusêÂªncia de duraêÂ§êÂ£o êÂ© mostrada como ê¢â¬Åsem duraêÂ§êÂ£oê¢â¬Â. Empates na faixa mais comum usam essa ordem, com a faixa desconhecida por êÂºltimo. O peso do conteêÂºdo usa o percentual fornecido pelo radar, sem recalcular nem inferir uma causa.

## As 5 etapas

1. [Escolher o assunto](metodo/1-escolher-assunto.md).
2. [Escrever um roteiro com gancho](metodo/2-roteiro-com-gancho.md).
3. [Produzir sem rosto com autoria](metodo/3-producao-sem-rosto.md).
4. [Publicar](metodo/4-publicar.md).
5. [Medir de novo](metodo/5-medir-no-radar.md).

Veja o [mêÂ©todo completo](metodo/README.md) e as [regras do YouTube conferidas em 13/11/2026](metodo/regras-youtube.md).

## O processo, do inêÂ­cio ao fim

1. ê°Å¸Â§Â  **VocêÂª:** escolha um assunto amplo e gere/baixe `dados.json` na ferramenta do [radar](https://linnoff88-dev.github.io/
2. ê¢Å¡â¢ê¯Â¸Â **Script:** execute `python3 pautas.py /caminho/dados.json`. Leia os nêÂºmeros em `saida/pautas.md`.
3. ê°Å¸Â§Â  **VocêÂª:** escolha uma pauta com pelo menos dois canais. Escreva uma dor, uma promessa e um teste prêÂ³prio no seu editor de texto. Siga [o roteiro](metodo/2-roteiro-com-gancho.md).
4. ê°Å¸Â§Â  **VocêÂª:** grave a tela ou desenhe um diagrama, faêÂ§a o teste e explique com sua narraêÂ§êÂ£o ou escrita. Use seu gravador de tela e editor de vêÂ­deo.
5. ê¢Å¡â¢ê¯Â¸Â **Script:** antes de compartilhar os textos, rode `python3 checa_sem_fonte.py /caminho/dados.json saida/pautas.md saida/pautas.json /caminho/roteiro.txt`.
6. ê°Å¸Â§Â  **VocêÂª:** revise têÂ­tulo e miniatura no YouTube Studio e publique numa frequêÂªncia sustentêÂ¡vel.
7. ê°Å¸Â§Â  **VocêÂª:** sete dias depois, inclua seu canal/assunto no radar e gere outra exportaêÂ§êÂ£o.
8. ê¢Å¡â¢ê¯Â¸Â **Script:** rode `python3 pautas.py /caminho/dados-novos.json --saida saida/rodada-2`. ê°Å¸Â§Â  **VocêÂª:** compare o vêÂ­deo com o normal do seu canal e decida o prêÂ³ximo assunto.

## Fontes ficam privadas

Os relatêÂ³rios pêÂºblicos nêÂ£o trazem têÂ­tulos, canais, pessoas, descriêÂ§êÂµes, IDs nem links de vêÂ­deos. O terminal traz apenas um resumo e os filtros. O arquivo de entrada permanece no seu computador.

```bash
python3 pautas.py /caminho/dados.json --detalhes
```

SêÂ³ essa opêÂ§êÂ£o grava têÂ­tulos e canais em `saida/detalhes-PRIVADO.md`, com permissêÂ£o de leitura/escrita apenas para o dono. **NêÂ£o publique este arquivo.** Ele serve ao seu estudo. Inclui os grupos que passaram no filtro de vêÂ­deo, inclusive sinais fracos e temas excluêÂ­dos. Uma execuêÂ§êÂ£o posterior sem a opêÂ§êÂ£o nêÂ£o apaga o arquivo privado anterior; o terminal avisa se ele ainda existe.

O verificador procura strings inteiras, ignorando maiêÂºsculas, em `.md`, `.json`, `.html`, `.txt`, `.py`, `.yaml` e `.srt`. Pastas sêÂ£o percorridas recursivamente; `.git`, links simbêÂ³licos e arquivos chamados `detalhes-PRIVADO.md` sêÂ£o ignorados. Termos com menos de 5 caracteres e palavras comuns do dicionêÂ¡rio/stopwords sêÂ£o ignorados. Ele nêÂ£o reconhece parêÂ¡frases nem substitui sua revisêÂ£o. CêÂ³digo 0: limpo; 1: encontrou fonte, com texto mascarado; 2: erro de leitura. Ao checar o repositêÂ³rio inteiro, a prêÂ³pria entrada sintêÂ©tica serêÂ¡ apontada: ela contêÂ©m as fontes inventadas de propêÂ³sito. Confira os arquivos que pretende publicar.

## Exemplo e manutenêÂ§êÂ£o

[Veja o relatêÂ³rio sintêÂ©tico](exemplos/pautas-exemplo.md). Para regenerêÂ¡-lo:

```bash
python3 pautas.py exemplos/dados-sintetico.json --saida saida/exemplo
cp saida/exemplo/pautas.md exemplos/pautas-exemplo.md
python3 checa_sem_fonte.py exemplos/dados-sintetico.json exemplos/pautas-exemplo.md
python3 -m unittest discover -s tests
```

## LicenêÂ§a

[MIT](LICENSE), linnoff88-dev, 2026. VersêÂ£o [1.0.0](VERSION).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>