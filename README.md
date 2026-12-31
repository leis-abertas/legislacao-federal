# Legislação federal

Leis e decretos federais, normas de órgãos reguladores, jurisprudência vinculante e tratados do Brasil, em Markdown.

## Organização dos arquivos

Cada norma é um arquivo Markdown, com um cabeçalho YAML que traz título, tipo, número, data, ementa e o link da fonte oficial. O formato está descrito no [`leis-abertas`](https://github.com/leis-abertas/leis-abertas).

| Pasta | Conteúdo |
|---|---|
| `constituicao.md` | Constituição Federal |
| `federal/<tipo>/<ano>/` | Leis, decretos, medidas provisórias, resoluções do Congresso e outros atos |
| `reguladores/<orgao>/<tipo>/<ano>/` | Portarias, resoluções e instruções de ministérios, agências e conselhos |
| [`reguladores/rfb/<ano>/<mês>/`](reguladores/rfb/README.md) | Atos da Receita Federal |
| [`reguladores/anvisa/resolucoes/<ano>/<mês>/`](reguladores/anvisa/resolucoes/README.md) | Resoluções da Anvisa, pelo mês da publicação |
| [`reguladores/ms/portarias/<ano>/<mês>/`](reguladores/ms/portarias/README.md) | Portarias do Ministério da Saúde, pelo mês da publicação |
| `jurisprudencia/<tribunal>/` | Súmulas e teses vinculantes |
| [`jurisprudencia/stf/controle-concentrado/<classe>/`](jurisprudencia/stf/controle-concentrado/README.md) | Processos ADI (por faixa de número), ADPF, ADC e ADO |
| `tratados/` | Tratados internacionais |

O arquivo `_falhas.jsonl`, quando existe, lista o que não pôde ser obtido, com o motivo.

## Coleta e situação

O código, o plano de coleta e as issues ficam no repositório [`leis-abertas`](https://github.com/leis-abertas/leis-abertas). Abra lá os avisos de erro em normas.

## Origem e crédito

O acervo foi criado por João Davi ([`ctresb`](https://github.com/ctresb)) no projeto [`ctresb/leis`](https://github.com/ctresb/leis), que guarda o histórico original, com um commit por norma. Este repositório começou com o conteúdo daquele projeto em 31/12/2026.

Quem assinou as normas está em [`SIGNATARIOS.md`](SIGNATARIOS.md).

## Licença

Os textos das normas são atos oficiais e não têm proteção autoral (art. 8º, I, da Lei nº 9.610/98). O restante segue a licença MIT, em [`LICENSE`](LICENSE).

**Este repositório não substitui a publicação oficial.** Confira sempre o link da fonte.
