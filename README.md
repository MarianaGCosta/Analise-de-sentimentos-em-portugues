# Avaliação de métodos de análise de sentimentos em português

Este repositório contém os materiais, dados e implementações computacionais desenvolvidos no âmbito de uma pesquisa de mestrado sobre uma avaliação linguisticamente informada de métodos de análise de sentimentos em português, com ênfase no processamento de expressões multipalavras (MWEs) e de suas propriedades linguísticas que podem interferir na classificação da polaridade.

O projeto foi desenvolvido no Programa de Pós-Graduação em Informática (PPGI) da Universidade Federal do Rio de Janeiro (UFRJ), com financiamento de bolsa CAPES/DS.

## EXPRESSE

O EXPRESSE é um benchmark de análise de sentimentos em português concebido para permitir uma avaliação orientada por fenômenos linguísticos, com foco em expressões multipalavras.

O benchmark é formado pelos exemplos selecionados e anotados para os experimentos. Os bancos de dados utilizados durante a coleta funcionam como fontes de exemplos: não integram o benchmark em sua totalidade.

A versão utilizada nos experimentos reúne **1.005 exemplos**, distribuídos em:

- **921 exemplos com expressões multipalavras**;
- **84 dados de controle**, utilizados para comparação com exemplos que apresentam as expressões investigadas.

Os exemplos foram classificados quanto à polaridade em três categorias: positiva, negativa e neutra.

Além do rótulo de sentimento, os dados foram descritos quanto às propriedades linguísticas das expressões.

| Campo | Descrição |
| --- | --- |
| `Rótulo` | Sentimento atribuído ao exemplo: positivo, negativo ou neutro. |
| `Discordância entre anotadores` | Indica a ocorrência de divergência na anotação ou a ausência de informação registrada. |
| `Fenômeno` | Identifica o exemplo como dado de controle ou expressão multipalavra. |
| `Expressão` | Registra a expressão multipalavra investigada, quando aplicável. |
| `Elemento interveniente` | Registra o elemento interveniente, quando aplicável. |
| `Presença de elemento interveniente` | Indica a presença elemento interveniente entre os componentes da expressão. |
| `Fixidez` | Caracteriza o grau de fixidez formal da expressão, entre fixo e variável |
| `Composicionalidade` | Descreve o grau em que o significado da expressão pode ser interpretado a partir de seus componentes, entre composicional, parcialmente composicional e não composicional |
| `Força Avaliativa` | Diz respeito à relevância da expressão para a atribuição de sentimento do dado. |
| `Origem` | Endereço de hospedagem do dataset de onde o dado foi extraído. |
| `Licença` | Licença de uso do dataset original, quando indicada. |

## Métodoos e modelos avaliados

| Abordagem | Método/modelo | Descrição geral |
| --- | --- | --- |
| Lexical | SentiWordNet-PT-BR | Abordagem baseada em léxico de sentimentos, com atribuição de polaridade a partir de informações lexicais. |
| Aprendizado de máquina tradicional | Naive Bayes com TF-IDF | Classificador probabilístico que utiliza representações vetoriais ponderadas dos termos. |
| Rede neural recorrente | LSTM | Modelo neural recorrente empregado na classificação de sequências textuais. |
| Transformers | BERTimbau | Modelo pré-treinado para o português após ajuste fino. |

A configuração experimental específica de cada modelo, assim como os parâmetros utilizados, deve ser consultada nos respectivos notebook.

## Organização do repositório

O repositório está organizado nas seguintes pastas e arquivos:

```text
Analise-de-sentimentos-em-portugues/
├── Dados do benchmark/
├── dados-de-treinamento/
├── modelos/
├── notebooks/
├── [análise-sentimento] Manual de anotação dos dados-1.pdf
└── README.md
```

## Citação e referência ao projeto

Este repositório reúne materiais computacionais e dados associados a uma pesquisa de mestrado desenvolvida no Programa de Pós-Graduação em Informática da Universidade Federal do Rio de Janeiro.

Ao utilizar os dados, os notebooks ou os procedimentos aqui disponibilizados, recomenda-se citar a pesquisa acadêmica de origem e as fontes de dados utilizadas, respeitando as condições de uso e atribuição de cada recurso.

## Autoria e contato

**Mariana Gonçalves da Costa**  
Programa de Pós-Graduação em Informática (PPGI)  
Universidade Federal do Rio de Janeiro (UFRJ)

**Sérgio Manuel Serra da Cruz** (Orientador)
Programa de Pós-Graduação em Informática (PPGI)  
Universidade Federal do Rio de Janeiro (UFRJ)

**Marcia dos Santos Machado Vieira** (Co-orientadora
Programa de Pós-Graduação em Letras Vernáculas (PPGLEV)
Universidade Federal do Rio de Janeiro (UFRJ)

Repositório: [Analise-de-sentimentos-em-portugues](https://github.com/MarianaGCosta/Analise-de-sentimentos-em-portugues)

---

Este projeto foi desenvolvido no contexto de pesquisa acadêmica, com financiamento de bolsa CAPES/DS
