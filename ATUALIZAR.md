# Como atualizar as novidades

O arquivo `novidades.json` tem esta forma:

```json
{
  "atualizado": "DD/MM/AAAA",
  "itens": [
    {
      "cidade": "goiania",
      "d": "AAAA-MM-DD",
      "lei": "Nome da norma e artigo",
      "res": "Resumo em linguagem simples para iniciante: o que muda na prática para uma empresa de incorporação, construção e venda de loteamentos.",
      "u": "https://link-da-fonte",
      "f": "Nome da fonte",
      "of": 1
    }
  ]
}
```

- `cidade`: goiania, aparecida, sao-paulo, rio-verde, trindade, silvania, mineiros, cacapava, senador-canedo, ou `todas` para mudança nacional.
- `d`: data de publicação da norma ou do comunicado (não a data da busca).
- `of`: 1 se a fonte é site oficial (prefeitura, câmara, diário oficial, gov.br, planalto); 0 se é imprensa ou site de terceiros.
- Itens com `d` nos últimos 7 dias aparecem como *NOVO.
- Nunca apagar itens antigos; não repetir item que já exista (mesma cidade, data e norma).
- Só incluir o que tiver fonte com link.

## Como escrever o resumo (`res`)
- Linguagem de leigo: qualquer pessoa deve entender sem saber nada de tributos.
- Explicar toda sigla na primeira vez (ex.: "CBS (o imposto federal novo que substitui o PIS e a COFINS)").
- Trocar jargão por palavras comuns (ex.: "base de cálculo" → "valor sobre o qual se paga o imposto"; "decêndio" → a data do dia).
- Frases curtas; dar um exemplo quando a regra for confusa.
- Terminar com "Na prática para nós:" dizendo o que muda ou o que fazer.

## Aba Reforma Tributária (#reforma)
- A página `#reforma` mostra sozinha, em "Novidades da reforma", os itens do `novidades.json` cujo `lei` ou `res` cite IBS, CBS, LC 214, LC 227, reforma, CGIBS, Senado, ITBI ou split payment. Basta escrever o item normalmente (em geral com `cidade: "todas"`).
