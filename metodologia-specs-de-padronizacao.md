# Como criar specs de nomenclatura e arquitetura para agentes de IA

Playbook extraído de um caso real, para ser repetido em **outro repositório**. Os nomes de recursos, camadas e
comandos abaixo são genéricos de propósito (`widgets`, `ProjetoA`).
O objetivo: agentes e pessoas conseguem planejar, implementar e revisar código seguindo os padrões do projeto
**sem reler o codebase a cada tarefa**.

## 1. Ideia central

Os padrões de um projeto estão espalhados em cinco lugares, e nenhum deles sozinho serve a um agente:

| Fonte                                  | O que tem                              | Por que não basta                                   |
| -------------------------------------- | -------------------------------------- | --------------------------------------------------- |
| Instruções do repo (`CLAUDE.md`, etc.) | regras em prosa, misturadas com deploy | longo, sem modelo canônico, sem checklist           |
| Linters e travas de CI                 | o que dá para checar por máquina       | só o piso: não veem estrutura, nem nome fora do padrão |
| Código existente                       | o padrão de fato                       | cada tarefa obriga a redescobrir                    |
| Histórico de revisão (PRs, comentários)| o que o mantenedor realmente cobra     | ninguém lê de novo                                  |
| Memória/feedback acumulado             | correções repetidas                    | fica solto, fora do repo                            |

A spec **destila essas fontes em arquivos curtos**, cada um com: regra, **modelo canônico (caminho real)** e
**o que reprova**. Um agente revisor lê só esses arquivos e o irmão do arquivo que está conferindo.

## 2. Resultado final (estrutura entregue)

```
docs/standards/
  README.md                   índice, fluxo obrigatório, checklist de validação de diff
  nomenclatura.md             regra de nomes, nomes de arquivo por espécie, allowlist, comentários
  arquitetura-camadas.md      mapa de pastas, direção dos imports, onde colocar código novo
  acesso-a-dados.md           padrão da camada de acesso a dados (adapte à sua camada)
  camada-http.md               padrão da camada HTTP (adapte)
  schema-e-migrations.md      schema, migrations, datas
  testes-e-verificacao.md     comandos, o que nunca rodar, regras de PR
.claude/agents/revisor-padroes.md   agente somente leitura que valida um diff contra as specs
CLAUDE.md                     seção curta apontando para docs/standards/
```

Os nomes dos arquivos de camada dependem do projeto: crie **um arquivo por camada ou por área que tem padrão
próprio**, não copie os nomes acima.

## 3. Processo, passo a passo

### Passo 0: alinhar escopo e formato (não pule)

Antes de escrever, apresentar o desenho e **obter aprovação**. Foi feito assim:

1. Classificar o pedido: documentos novos, sem fluxo existente a alterar = trabalho de desenho, não correção.
2. Levantar contexto mínimo (listar pastas, ver o que já existe: instruções, travas, agentes, specs).
3. Fazer **uma** pergunta que muda o resultado: onde e em que formato ficam as specs. Opções: (a) specs +
   agente revisor, (b) só specs, (c) reorganizar o arquivo de instruções. Foi escolhida a (a).
4. Apresentar a lista de arquivos, o que cada um cobre e o que **não** será feito (sem commit antes do pedido).

### Passo 1: inventariar o que já existe

```bash
ls; ls docs; ls .claude .claude/agents 2>/dev/null
wc -l CLAUDE.md AGENTS.md README.md 2>/dev/null
cat package.json | grep -n "lint\|test\|knip"        # travas e scripts de verificação
ls tools 2>/dev/null; ls .eslintrc* .prettierrc* knip.json jsconfig.json tsconfig.json 2>/dev/null
ls docs/**/specs 2>/dev/null | tail -20               # specs de feature anteriores
git log --oneline -20
```

Registrar: quais regras já estão escritas, quais são **executáveis** (lint, CI) e quais só existem em prosa.
Cada regra só em prosa é candidata a checklist; cada regra executável vira "piso" citado na spec.

### Passo 2: ler as travas executáveis para saber o que elas NÃO pegam

No projeto de origem foram lidos: o checker de nomenclatura (cabeçalho e escopo), `.eslintrc.imports.cjs`,
a allowlist e a denylist. Perguntas a responder por trava:

- O que ela confere e em que escopo (só o diff? o repo todo?).
- Quais exceções existem e em que formato?
- **O que ela não vê** (ex.: conector de nomes fora do padrão, estrutura fora do padrão, rota sem política). É isso
  que o agente revisor precisa cobrir à mão.

### Passo 3: mapear as camadas e escolher um **modelo canônico** por camada

Para cada camada (rota, módulo, regra pura, repositório, entidade, migration, teste, job, runner...):

1. Listar a pasta (`ls`) para ver o padrão de nomes e sufixos (`X.js`, `XRules.js`, `XWrite.js`, `X.test.js`).
2. Escolher **um** arquivo bem feito e recente como modelo (preferir o que o mantenedor já aprovou).
3. Lê-lo por inteiro **uma vez**, e extrair: estrutura da classe/módulo, constantes de topo, tratamento de erro,
   ciclo de vida de recursos (abrir/fechar conexão), imports permitidos.
4. Conferir o **agregador** (arquivo que registra módulos/rotas) para saber o passo "esqueci de registrar".
5. Conferir a **tabela de políticas/registro** obrigatório e o teste que quebra se faltar entrada.

No caso de origem, o modelo canônico de uma feature inteira foi um único recurso (aqui chamado `widgets`: rota,
módulo, regras, escrita, repositório, entidade, testes). Um recurso ponta a ponta serve de "exemplo vivo" para todas
as camadas.

### Passo 4: minerar as correções repetidas (a fonte mais valiosa)

Regras que o mantenedor já cobrou mais de uma vez são as que o agente mais erra. Onde buscar:

- Memória/feedback do agente (se existir), arquivos de notas do projeto.
- Comentários de revisão de PRs: `gh api repos/<org>/<repo>/pulls/<n>/comments` e `gh pr list --state merged`.
- Histórico de commits de correção: `git log --grep="fix\|rename\|renomear" --oneline`.
- Issues de dívida técnica sobre nomes e estrutura.

Para cada achado, registrar: **regra**, **por quê** (o incidente) e **exemplo que reprova / corrige**. Exemplos do
caso de origem: o conector entre palavras de um nome era sempre o mesmo termo em inglês, nunca o equivalente
no idioma local; o verbo de upsert era sempre o mesmo; helper genérico (`buildRow`) vira nome específico
(`buildWidgetRow`); a lista de exceções do lint não cala adjetivo; migration que outra lógica consome vai em PR
próprio; o script de lint com `--fix` não pode ser usado para verificar porque reformata o repo inteiro.

### Passo 5: validar cada afirmação contra o código antes de escrevê-la

Regra de ouro: **não escrever na spec o que não foi visto no código**. Exemplos de checagens feitas:

- Confirmar nomes de funções e arquivos citados (`grep`, `ls`).
- Confirmar o formato de uma entrada de allowlist lendo o cabeçalho do arquivo.
- Confirmar o padrão de nome com grep: se o grep achar contraexemplo, a regra não é "exceptionless".
- Quando a fonte é memória ou nota antiga e o código **contradiz** (ex.: uma flag que a nota diz não ter efeito mas o
  código ainda usa), **escrever a regra e anotar o legado**, em vez de omitir ou afirmar sem ressalva.

### Passo 6: escrever cada arquivo no mesmo molde

Molde de uma spec de camada:

1. Uma frase de propósito + ponteiro para o modelo canônico.
2. Estrutura (trecho de código curto copiado do modelo, não inventado).
3. **Nunca** (lista curta de proibições).
4. Armadilhas conhecidas (o que quebra em silêncio).
5. Tabela "reprova → corrija" com exemplos concretos.

O `README.md` leva: tabela "vou mexer em X → leia Y", **fluxo obrigatório** (planejar com irmão → implementar →
conferir arquivo por arquivo → revisão automatizada) e o **checklist de validação** com uma linha por regra e o
arquivo da spec entre parênteses.

### Passo 7: criar o agente revisor

Arquivo `.claude/agents/revisor-padroes.md` (frontmatter `name`, `description`, `tools`, `model`). Decisões:

- **Somente leitura**: ferramentas `Bash, Read, Grep, Glob`; proibido editar, commitar ou rodar o que altera
  arquivos (por exemplo, o script de lint que roda com `--fix`).
- Lê só o README e as specs da camada tocada; abre só o **irmão** de cada arquivo do diff.
- Roda as travas de leitura (lint de nomes e de imports) e relata como piso, não como conclusão.
- Saída fixa: resumo, **tabela arquivo → irmão consultado → resultado**, achados com `caminho:linha` + regra + correção,
  resultado das travas, pendências manuais.
- Não inventa regra: o que não está nas specs é marcado "sugestão". Divergência entre spec e código do modelo é
  reportada como "spec desatualizada".

### Passo 8: conectar ao fluxo existente

- Seção curta no arquivo de instruções do repo (`CLAUDE.md`/`AGENTS.md`) apontando para o README das specs.
  **Não** mover o conteúdo existente: ele fica como resumo, e a spec resolve divergência (código do modelo manda).
- Links em `.md` com URL absoluta do repositório se for essa a convenção do projeto (aqui era).
- PR em `docs:`, com título sem parênteses se houver gerador de changelog que sofre com isso, assignee e labels do
  repo. Branch nova a partir da `main`, arquivos adicionados **por nome**.

## 4. Prompt reutilizável para rodar no outro repositório

Cole no agente (Claude Code) do novo repositório, ajustando o que está entre `<>`:

```text
Quero criar especificações de padronização (nomenclatura e arquitetura) para que agentes de IA validem e
implementem código sem reler o codebase a cada tarefa.

Siga este processo:
1. Inventarie o que já existe: arquivo de instruções do repo, scripts de lint/CI/knip, configs de lint, specs
   anteriores, agentes em .claude/. Liste quais regras são executáveis e quais só estão em prosa.
2. Leia as travas executáveis e registre o que cada uma NÃO verifica.
3. Mapeie as camadas (<lista: rotas, serviços, repositórios, entidades, migrations, testes, jobs...>). Para cada
   uma, escolha UM arquivo canônico recente e bem feito, leia-o por inteiro e extraia estrutura, erros,
   ciclo de vida de recursos e imports permitidos. Confira também o agregador/registro obrigatório de cada camada.
4. Minere correções repetidas: comentários de revisão de PRs mesclados (gh api), commits de fix/rename, issues de
   dívida técnica, notas do projeto. Registre regra, motivo e exemplo que reprova/corrige.
5. Valide cada afirmação contra o código (grep/ls) antes de escrevê-la. Se uma fonte contradiz o código, escreva
   a regra e anote o legado.
6. ANTES de escrever arquivos, apresente o desenho (lista de arquivos, escopo, o que não será feito) e espere
   minha aprovação.
7. Crie docs/standards/ com um README (índice, fluxo obrigatório, checklist de validação de diff) e um arquivo por
   camada, cada um com: propósito, modelo canônico com caminho real, estrutura, "nunca", armadilhas e tabela
   reprova → corrija.
8. Crie .claude/agents/revisor-padroes.md: somente leitura, lê só o README e as specs da camada tocada, compara
   cada arquivo do diff com seu irmão, roda as travas de leitura e devolve tabela arquivo → irmão → resultado com
   achados em caminho:linha. Não pode editar nada nem rodar comandos que alterem arquivos.
9. Adicione ao arquivo de instruções do repo uma seção curta apontando para docs/standards/, sem mover o
   conteúdo existente.
10. Não commite nem abra PR sem eu pedir. Quando pedir: branch nova a partir da base, arquivos adicionados por
    nome, PR com assignee e labels existentes.

Responda em <idioma>. Idioma dos identificadores do código: <regra do projeto>.
```

## 5. O que adaptar ao outro repositório

- **Idioma e vocabulário:** no caso de origem, identificadores em inglês com exceção para substantivos de
  domínio no idioma local e formato de dado. Seu repositório pode ter outra regra: leve o vocabulário de domínio
  para a spec de nomenclatura.
- **Camadas:** os nomes `acesso-a-dados`, `camada-http` e `schema-e-migrations` são do caso de origem. Troque
  pelas camadas reais (controllers, services, hooks, componentes, stores...).
- **Travas:** cite os scripts do novo repo (`npm run lint`, `tsc`, `pytest`...) e o que cada um não cobre.
- **Gerador de changelog / convenção de PR:** leve só o que o novo repo usa.
- **Agente revisor:** ajuste `tools` e `model` ao que a conta permite.
- **Conta diferente:** nada aqui depende de credenciais; `gh` precisa estar autenticado na outra conta
  (`gh auth status`) para minerar PRs e criar o PR.

## 6. Limites e cuidados

- A spec **envelhece**: inclua a regra "divergência entre spec e modelo canônico = corrigir a spec no mesmo PR".
- O agente revisor do projeto de origem **não foi testado em um diff real** ao ser entregue. Rode-o num PR recente
  já revisado e compare os achados com os comentários humanos para calibrar.
  O [caso de uso](casos-de-uso/revisor-de-padroes-em-aplicacao-web.md) mostra o que essa calibração encontrou em
  outro repositório.
- Specs derivadas de memória/notas podem carregar regras desatualizadas: valide contra o código (Passo 5).
- Não coloque segredos, hosts internos ou nomes de contas nas specs; elas vão para o repositório.
- Evite copiar regras do projeto de origem que só fazem sentido lá (ex.: nome de tabela, política de deploy).
