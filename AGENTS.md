# AGENTS.md

Orientações especializadas para agentes de IA trabalhando com este repositório de conteúdo.

## Contexto do Projeto

Este é o repositório de **conteúdo** do Data Labs (Caramelo Tech):

- **Conteúdo publicado:** só o que está em `notes/`, Markdown puro em português brasileiro, sem frontmatter
- **Publicação:** o repositório hub [labs](https://github.com/caramelotech/labs) busca as notas daqui e publica em `https://caramelotech.com.br/labs/data/`
- **Sem build:** o único comando do repositório é o lint do Markdown
- **Exemplos:** `examples/` guarda código de apoio, que não vai para o site. `examples/eda-charts/gerar_graficos_bivariados.py` gera imagens de `notes/ciencia-de-dados/assets/`: para mudar uma delas, edite o script e gere de novo

Veja o [README.md](README.md) para a visão geral do repositório.

## Seções de conteúdo

Cada pasta em `notes/` é uma seção do site. Use o escopo para decidir onde uma nota nova entra. Esta lista só muda quando uma seção é criada ou muda de escopo.

- **`fundamentos/`** - introdução e conceitos básicos de dados
- **`sql/`** - SQL do zero: tabelas, consultas, joins, normalização e transações
- **`power-bi/`** - Power Query, modelagem, DAX, visuais e publicação
- **`ciencia-de-dados/`** - fluxo com Python: coleta, limpeza, análise exploratória, visualização e dashboards
- **`machine-learning/`** - algoritmos, métricas, validação, séries temporais e linguagem natural
- **`ml-em-producao/`** - deploy, MLOps, design de sistemas de ML e monitoramento
- **`projetos/`** - ideias de projetos para portfólio
- **`pratica/`** - exercícios, projetos guiados e entrevista de SQL

## Tarefas Comuns

### Adicionar uma nova nota

1. **Escolha a pasta pelo escopo** em "Seções de conteúdo". Se nenhuma cobre o tema e há material para 2 ou 3 notas, crie uma seção
2. **Nomeie com prefixo numérico** para controlar a ordem na barra lateral: use o número seguinte ao da última nota da pasta
3. **Primeira linha = título:** comece o arquivo com `# Título da Nota` - o site usa esse H1 como título da página
4. **Sem frontmatter:** escreva direto o Markdown

Exemplo de nota nova (`notes/sql/NN-nome-do-topico.md`):

```markdown
# Título da Nota

## Introdução

Conteúdo aqui...
```

### Criar nova seção de tema

1. Crie a subpasta em `notes/nova-secao/` com ao menos uma nota
2. Adicione a seção em `sidebar.json`:

   ```json
   { "label": "Título da Seção", "directory": "nova-secao" }
   ```

3. Descreva o escopo da nova pasta em "Seções de conteúdo", no `notes/index.md` e na tabela "Conteúdo" do `README.md`

## Regras de Conteúdo

- Use **hífens (-)**, não travessões (—)
- NÃO use `---` para separar seções (apenas para notas/atribuições no final do arquivo)
- Apenas um `# H1` por arquivo, na primeira linha
- Imagens ficam junto das notas e são referenciadas com caminho relativo em sintaxe Markdown: `![descrição](./assets/img.png)` - nunca `<img>` HTML nem caminho absoluto
- Links para outras notas do site: caminho completo `/labs/data/<pasta>/<arquivo-sem-.md>/`, com o prefixo numérico (ex: `/labs/data/ciencia-de-dados/01-o-que-e-ciencia-de-dados/`)

## Lint do Markdown

O workflow `lint-markdown.yml` valida `notes/**/*.md`, `README.md` e `AGENTS.md` em pull requests e na `main`. Depois de editar, rode `npx --yes markdownlint-cli2 --fix` e corrija à mão o que sobrar.

## Publicação

- Push em `main` alterando `notes/` ou `sidebar.json` dispara o workflow `notify-hub.yml`, que aciona o rebuild do site no hub
- Para validar como a nota fica no site, clone o hub ao lado deste repositório e rode nele: `npm install && npm run fetch:local && npm run build`

## Git Conventions

- **NUNCA** fazer `git commit` ou `git push` automaticamente
- Apenas executar comandos git quando explicitamente solicitado pelo usuário
- Comunicar claramente o que será commitado antes de executar
