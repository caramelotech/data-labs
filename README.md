# Data Labs

Notas, exercícios e exemplos em português para aprender a trabalhar com dados: SQL, Power BI, ciência de dados e machine learning.

Você pode ler no [site do lab](https://caramelotech.com.br/labs/data/) ou direto aqui, na pasta `notes/`.

## Conteúdo

| Seção            | Escopo                                                                       |
| ---------------- | ---------------------------------------------------------------------------- |
| Fundamentos      | Introdução, conceitos básicos e tópicos avançados                            |
| SQL              | Linguagem SQL do zero: estrutura, consultas, joins e transações              |
| Power BI         | Business intelligence com Power BI: Power Query, modelagem e DAX             |
| Ciência de dados | Fluxo de ciência de dados com Python: coleta, preparação, EDA e visualização |
| Machine learning | Algoritmos, métricas, validação e tópicos como séries temporais e NLP        |
| ML em produção   | Deploy, MLOps, design de sistemas de ML e monitoramento                      |
| Projetos         | Ideias de projetos práticos para portfólio                                   |
| Prática          | Exercícios, projetos e preparação para entrevistas                           |

## Estrutura do repositório

```text
data-labs/
├── notes/           -> Notas em Markdown puro publicadas no Caramelo Labs
│   └── pratica/     -> Exercícios e projetos propostos
├── examples/        -> Exemplos de código e projetos implementados de dados
├── sidebar.json     -> Ordem das seções no hub
├── .github/         -> Automações do repositório
└── LICENSE
```

O site é montado por outro repositório, o [hub dos labs](https://github.com/caramelotech/labs), que busca as notas daqui.

## Como estudar

1. Comece pelo [site do lab](https://caramelotech.com.br/labs/data/) ou pelas notas em `notes/`
2. Siga a ordem sugerida em `sidebar.json`
3. Use `examples/` para ver implementações prontas
4. Pratique com os [exercícios](notes/pratica/01-exercicios.md)
5. Escolha um dos [projetos](notes/pratica/02-projetos.md) e construa o seu

## Escrevendo notas

As notas em `notes/` são Markdown puro, sem frontmatter (o bloco de metadados no topo do arquivo):

- A primeira linha da nota deve ser o título: `# Título da Nota`
- Use prefixo numérico no nome do arquivo para controlar a ordem: `01-introducao.md`, `02-conceitos.md`
- Agrupe conteúdos por tema em subpastas
- Imagens ficam junto das notas e usam caminho relativo
- Links internos publicados no hub usam o caminho completo: `/labs/data/<secao>/<arquivo-com-prefixo>/`

Ao criar uma nova subpasta de tema, adicione a seção correspondente em `sidebar.json`.

## Como contribuir

O [guia de contribuição](https://github.com/caramelotech/.github/blob/main/.github/CONTRIBUTING.md) da Caramelo Tech mostra o caminho do fork ao pull request. Neste lab, siga também estes pontos:

- Escreva em português, com exemplos curtos, e explique o porquê além do como
- Em cada exercício, informe o objetivo, o nível (iniciante, intermediário ou avançado) e os critérios de sucesso em checklist
- Em cada projeto, informe o objetivo, os requisitos em checklist e um exemplo de entregável

Dá para revisar as notas direto no GitHub. Se quiser ver como ficam no site, clone o [hub](https://github.com/caramelotech/labs) ao lado deste repositório e rode dentro dele:

```bash
npm install
npm run fetch:local
npm run dev
```

Um projeto [Caramelo Tech](https://caramelotech.com.br).
