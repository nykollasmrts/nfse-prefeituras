# Como atualizar as novidades

O arquivo `novidades.json` tem esta forma:

```json
{
  "atualizado": "DD/MM/AAAA",
  "itens": [
    {
      "cidade": "goiania",
      "setor": ["geral"],
      "regime": ["todos"],
      "d": "AAAA-MM-DD",
      "lei": "Nome da norma e artigo",
      "res": "Resumo em linguagem simples para iniciante: o que muda na prática e para quem.",
      "u": "https://link-da-fonte",
      "f": "Nome da fonte",
      "of": 1
    }
  ]
}
```

- `cidade`: goiania, aparecida, sao-paulo, rio-verde, trindade, silvania, mineiros, cacapava, senador-canedo, ou `todas` para mudança nacional.
- `setor`: lista com um ou mais destes códigos: `geral` (vale para todos os setores), `imoveis` (imóveis e construção), `comercio`, `industria`, `servicos` (serviços em geral), `saude`, `educacao`, `agro`, `transporte`, `financeiro` (financeiro e seguros), `bpo` (BPO financeiro: terceirização de contas a pagar e a receber, conciliação, cobrança, contabilidade), `tecnologia`, `turismo` (hotelaria, bares e turismo), `liberais` (profissionais liberais), `cooperativas`.
- `regime`: lista com um ou mais destes códigos: `todos`, `simples` (Simples Nacional), `mei`, `presumido` (Lucro Presumido), `real` (Lucro Real).
- O painel `#painel` filtra as novidades por setor, regime, cidade e pela categoria que cada pessoa dá a cada novidade (salva no navegador).
- `d`: data de publicação da norma ou do comunicado (não a data da busca).
- `of`: 1 se a fonte é site oficial (prefeitura, câmara, diário oficial, gov.br, planalto); 0 se é imprensa ou site de terceiros.
- Itens com `d` nos últimos 7 dias aparecem como *NOVO.
- Não apagar itens antigos, exceto o que for de norma revogada (ver "Só leis vigentes"); não repetir item que já exista (mesma cidade, data e norma).
- Só incluir o que tiver fonte com link.

## Como escrever o resumo (`res`)
- Linguagem de leigo: qualquer pessoa deve entender sem saber nada de tributos.
- Explicar toda sigla na primeira vez (ex.: "CBS (o imposto federal novo que substitui o PIS e a COFINS)").
- Trocar jargão por palavras comuns (ex.: "base de cálculo" → "valor sobre o qual se paga o imposto"; "decêndio" → a data do dia).
- Frases curtas; dar um exemplo quando a regra for confusa.
- Terminar com "Na prática:" dizendo o que muda ou o que fazer, e para quais setores e regimes. Não escrever em primeira pessoa ("nós", "nossa empresa"): o site é para empresas de qualquer setor e regime.

## Aba Reforma Tributária (#reforma)
- A página `#reforma` mostra sozinha, em "Novidades da reforma", os itens do `novidades.json` cujo `lei` ou `res` cite IBS, CBS, LC 214, LC 227, reforma, CGIBS, Senado, ITBI ou split payment. Basta escrever o item normalmente (em geral com `cidade: "todas"`).

## Só leis vigentes
- O site mostra só normas em vigor: leis, leis complementares, códigos tributários das prefeituras, decretos, instruções normativas, portarias, resoluções e atos.
- Toda atualização confere se as normas citadas no `index.html` (fichas das prefeituras, guia de notas, quadro "As leis do guia estão em vigor?", aba Reforma) e no `novidades.json` continuam valendo.
- Norma revogada sai do site. Se houver norma nova no lugar, troque a citação pela nova (com artigo e link). Não deixe menção à norma revogada.
- Norma que só deixa de valer numa data futura fica até essa data, com a data dita no texto.
- Projeto de lei não é norma: só entra como novidade, dizendo que ainda não é lei.
- Atualize a data "conferido em" do quadro de vigência.

## Códigos de serviço (guia de notas)
- Cada código traz o código nacional de 6 dígitos (cTribNac), o subitem da LC 116/2003 e a base legal: local do ISS (LC 116, art. 3º), retenção do ISS (art. 6º), IR e CSLL na fonte (IN RFB 2.356/2026) e INSS (Lei 8.212/1991, art. 31).
- Os campos `k` dos códigos dizem qual regra de IR/CSLL se aplica (`prof`, `limp`, `cons`, `man`, `seg`, `vig`, `mao`, `cred`, `com`, `pub`, `coop`, `info`, `obra`, `nao`); o texto da base legal sai da função `window.__BL` no `index.html`.
