# Caso de uso: o que um agente revisor de padrões pegaria

Um agente revisor, criado a partir de specs como as descritas na
[metodologia](../metodologia-specs-de-padronizacao.md), foi rodado sobre o diff de PRs de uma aplicação web em
TypeScript com renderização no servidor. A janela analisada foi de cerca de duas semanas.

Os dados foram anonimizados: PRs aparecem por letras, e nomes de produto, serviços e identificadores internos foram
removidos.

## Resumo

- Cerca de 7 em cada 10 PRs mergeados não receberam nenhum comentário de review.
- **46 PRs mergeados:** 33 sem comentário humano. Uma checagem automática por script achou desvio de padrão em 24 (52%).
- **12 mergeados lidos por inteiro pelo agente:** 103 reprovas de padrão e 31 problemas de correção ou risco, com ao
  menos um em cada PR. Em 9 deles, ninguém tinha comentado.
- **8 PRs abertos:** 7 teriam reprova e somam 20 problemas de correção ou risco. Em 6, o agente seria a primeira
  revisão.
- **2 PRs revertidos:** o agente apontou o motivo provável de um. O do outro não estava em nenhuma regra e virou regra.

**Conclusão do autor (opinião):** vale usar o revisor como primeira passada em todo PR, sem tirar o review humano, pois
os dois pegam coisas diferentes. Os desvios mecânicos mais comuns devem virar lint, para o review focar no que importa.

## Review humano e agente nos 12 PRs lidos

| PR | Comentários humanos | Reprovas | Sugestões | Correção ou risco |
| --- | ---: | ---: | ---: | ---: |
| A | 5 | 10 | 9 | 3 |
| B | 0 | 0 | 7 | 1 |
| C | 0 | 7 | 9 | 3 |
| D | 0 | 28 | 13 | 6 |
| E (revertido) | 0 | 1 | 4 | 1 |
| F | 0 | 16 | 12 | 4 |
| G | 0 | 7 | 12 | 3 |
| H | 0 | 1 | 12 | 2 |
| I | 2 | 26 | 18 | 3 |
| J | 0 | 0 | 6 | 3 |
| K (revertido) | 3 | 6 | 7 | 1 |
| L | 0 | 1 | 5 | 1 |

- Reprova só conta linha alterada pelo PR.
- Sugestão inclui código legado, decisões pendentes e riscos sem regra.
- "Correção ou risco" soma as reprovas e sugestões desses dois tipos.
- A amostra foi escolhida, não sorteada: inclui os 2 revertidos e os 3 com comentário humano.

## Exemplos de problemas encontrados

Problemas em PRs que já estavam em produção:

| Situação | O que o agente apontou | Verificação |
| --- | --- | --- |
| Verificação de cadastro no login | Toda resposta diferente de sucesso passou a ser erro. Se o serviço responde "não encontrado" para quem não tem cadastro, o usuário novo vê erro e não consegue se cadastrar | A confirmar |
| Cookie lido durante a montagem da página | Servidor não tem o cookie e navegador tem, o que gera erro de hidratação | Confirmado no código |
| Cálculo de prazo vencido | Servidor calcula em UTC e navegador no fuso local, então discordam nas últimas horas do dia do prazo. O teste não pegava porque fixava o fuso | Confirmado no código |

Outros riscos apontados, sem validação com os autores:

- Possível acesso a dado de outro cliente a partir de um identificador de agendamento.
- Feature flag que falha aberta: se a API de flags cai, a oferta que deveria estar oculta reaparece.
- Erro de paginação ou sessão expirada troca o conteúdo já carregado pela tela de erro.
- Validação de pagamento sem resposta limpa o carrinho sem avisar o cliente.

## Os dois reverts

| PR | Por que voltou | O agente previu? |
| --- | --- | --- |
| E: regra de horário de atendimento | Motivo não documentado | Provavelmente. Pediu para confirmar o horário com a operação |
| K: troca da origem de leitura de conteúdo | Sem a camada de cache, o volume na nova origem gerou custo | Em parte. Apontou a falta de alternativa se a origem falhasse, mas não o volume. Os 3 comentários humanos também não |

O risco de volume e custo ao trocar a origem de leitura virou armadilha na spec.

## Desvios mecânicos

Uma checagem automática nas linhas novas dos 46 PRs (cerca de 21 mil linhas) achou 128 desvios em 24 deles. Três regras
de tipagem somam 77% do total (98 de 128):

| Desvio | Ocorrências |
| --- | ---: |
| `\| null` no lugar do tipo utilitário do projeto | 49 |
| `any` novo | 35 |
| Import de tipo sem `import type` | 14 |
| `export default` | 9 |
| `Array<T>` | 7 |
| Import relativo com `../` | 7 |
| Outras 4 regras | 7 |

Esses desvios não quebram nada sozinhos, mas ocupam o review. Com lint, somem antes do PR.

A checagem automática não achou nenhum caso de valor que muda entre servidor e navegador. O agente, lendo o código,
achou 2.

## Humano e agente se completam

- **O review humano pega** desenho e intenção: modularizar um componente, separar uma configuração em duas, teste no
  lugar errado.
- **O agente pega** padrão e risco de execução: hidratação, fuso horário, chamada sem tempo limite, flag que falha
  aberta e acesso a dado de outro cliente.
- **Nenhum dos dois pegou** o custo de volume do PR K.

Nos 3 PRs com comentário humano, o agente revisou a versão final, já com os comentários atendidos, e ainda achou de 6 a
26 reprovas.

## PRs abertos

| PR | Reprovas | Correção ou risco | Destaque |
| --- | ---: | ---: | --- |
| M | 3 | 2 | Teste novo quebra depois do rebase |
| N | 0 | 0 | Linhas novas limpas |
| O | 1 | 3 | Layout pula em duas páginas |
| P | 5 | 2 | Cookie de sessão muda de validade |
| Q | 1 | 1 | A reprova era falso positivo |
| R | 26 | 6 | Botão preso no estado "Enviando..." |
| S | 1 | 1 | Consulta nova sem tempo limite |
| T | 9 | 5 | Clique em pagar pode esperar cerca de 21 segundos |

Cada PR levou de 2 a 11 minutos para revisar. Os autores ainda não tinham validado os achados.

## Calibração

- Em um PR aberto, os achados viraram o review. O mais grave, uma seção piscando na virada de horário, não estava em
  nenhum review humano e virou regra.
- Em outro, usado como gabarito, o agente reproduziu cerca de 80% dos apontamentos humanos cobertos pelas regras. O
  único falso positivo foi corrigido na spec.

O inventário gerou 13 ajustes nas specs, para tirar falsos positivos e cobrir o que escapou. Entre eles:

- Repetição de valor em teste passou a valer no máximo sugestão (era falso positivo em 4 PRs).
- Nova regra sobre a forma de exportar hooks.
- Armadilha de fuso horário em página montada no servidor.
- Armadilha de volume ao trocar a origem de leitura.
- Exceções e avisos de "não copie" nos arquivos usados como modelo.

## Limites

- A amostra de 12 é dirigida: a taxa de achados não vale para os 46.
- Os achados não foram validados com os autores. Só os 3 itens em produção foram olhados no código, e um deles ainda
  dependia de confirmação.
- A checagem dos 46 é aproximada: uma das regras usa busca por padrão de texto, e linhas de teste entram na conta.
- Em PR já mergeado, o agente não roda lint nem compilação.
