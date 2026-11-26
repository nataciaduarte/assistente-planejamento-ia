# Assistente de Planejamento com IA

Um assistente que transforma qualquer objetivo, de estudo, carreira ou negócio, em um plano com tarefas, rotina semanal, obstáculos previstos e revisão de progresso. Ele tem duas partes: um **Planner no Notion**, com cinco bases de dados ligadas entre si, e **cinco habilidades da IA do Notion**, que ensinam a IA cada etapa do método e gravam o resultado direto no Planner.

Projeto Final da trilha de criação de assistentes de IA da DIO.

> Todos os dados deste documento são fictícios. O estudo de caso usa a persona Camila Rocha, criada só para a demonstração.

![Estrutura do Planner](imagens/01-planner-estrutura.png)

---

## O problema

A maioria dos objetivos não falha por falta de vontade, e sim por falta de método. A pessoa começa com uma ideia vaga ("tirar uma certificação"), não sabe dividir em etapas, monta um plano que não cabe na semana real dela e, quando aparece o primeiro imprevisto, perde o fio e desiste. Pedir ajuda a um chat de IA resolve só em parte: a resposta fica perdida na conversa, e a cada semana é preciso explicar tudo de novo.

## A solução

O assistente segue o mesmo caminho para qualquer objetivo:

1. **Esclarece** o objetivo até ele ficar mensurável e com prazo.
2. **Transforma** o objetivo em fases e tarefas que cabem no tempo disponível.
3. **Adapta** as tarefas à rotina real da pessoa, nos horários que ela tem.
4. **Antecipa** os obstáculos prováveis, com sinal de alerta e alternativa.
5. **Revisa** o progresso toda semana e replaneja a semana seguinte.

Cada etapa é uma habilidade da IA do Notion. A pessoa chama a habilidade, conversa, confirma, e a IA registra tudo nas bases do Planner.

## Diferencial

- **As respostas viram dados.** As habilidades não só respondem no chat: elas criam e atualizam páginas nas bases do Planner. O plano fica salvo, organizado e pronto para a próxima semana.
- **As bases conversam entre si.** Objetivos, Plano de ação, Rotina, Obstáculos e Acompanhamento são ligados por relações. O Progresso do objetivo se calcula sozinho a partir das tarefas concluídas.
- **O método serve para qualquer objetivo.** Nenhuma habilidade foi escrita para Power BI ou para a Camila. O estudo de caso é só a prova de que o método funciona.
- **O plano se ajusta quando a vida acontece.** Quando a pessoa conta um imprevisto, a habilidade de obstáculos marca o que aconteceu e aponta a alternativa. A revisão semanal recalcula o ritmo e redistribui as tarefas sem inventar horários novos.
- **A IA pede confirmação antes de gravar.** Toda habilidade mostra a proposta em tabela e só registra no Planner depois do "confirmo".

---

## Recursos usados

### Notion

| Recurso | Para que usei | Por que escolhi |
|---|---|---|
| Página com bases de dados em linha | Reunir as cinco bases do Planner numa página só | A pessoa vê o plano inteiro rolando uma página, sem trocar de tela |
| Tipos de propriedade (Texto, Data, Número, Selecionar, Status) | Dar a cada informação o formato certo | Data permite ordenar por prazo, Número permite somar horas, Selecionar evita variações de escrita |
| Relação bidirecional | Ligar tarefas, blocos de rotina, obstáculos e revisões ao objetivo | Abrindo o objetivo, aparece tudo o que está ligado a ele; e a IA consegue navegar entre as bases |
| Rollup com "Percentual por grupo" | Calcular o Progresso a partir do Status das tarefas | O progresso nunca fica desatualizado, porque ninguém precisa digitar |
| Status personalizado | Previsto, Aconteceu e Resolvido na base Obstáculos | Obstáculo não é tarefa; o ciclo dele precisava de nomes próprios |
| Ordenação de visualização | Tarefas por prazo e obstáculos por chance | A tabela mostra primeiro o que é mais urgente ou mais provável |
| Habilidades (Biblioteca > Habilidades) | Guardar as instruções de cada etapa do método | A instrução fica escrita uma vez e é reutilizada em qualquer conversa |
| IA do Notion (chat com "/" e botão Executar) | Chamar a habilidade certa e conversar com ela | A IA já enxerga o Planner e consegue gravar nas bases |

### ChatGPT e outras ferramentas de IA

O assistente roda inteiro no Notion, com a IA do próprio Notion executando as habilidades. Não usei o ChatGPT nesta versão.

Para construir o projeto, usei o Claude como apoio: para estruturar as bases do Planner, escrever e revisar as instruções das habilidades e analisar os resultados dos testes. A execução das habilidades, os testes e os ajustes foram feitos no Notion.

Como as habilidades são textos com passos, regras e formato de resposta, elas podem ser levadas para outras ferramentas, como o ChatGPT ou o Claude, numa próxima etapa.

---

## Estrutura do Planner

O Planner tem cinco bases. A base Objetivos é o centro: as outras quatro se ligam a ela.

```
                    Objetivos
      ┌──────────┬──────┴──────┬──────────────┐
 Plano de ação  Obstáculos  Acompanhamento    │
      │                         │             │
      ├──── Rotina              └── Tarefas revisadas (Plano de ação)
      │
 (Progresso = % de tarefas concluídas)
```

### Objetivos

| Propriedade | Tipo | Função |
|---|---|---|
| Objetivo | Título | Nome do objetivo |
| Prazo final | Data | Data limite |
| Critério de sucesso | Texto | Como saber que o objetivo foi atingido |
| Motivo | Texto | Por que a pessoa quer isso |
| Ponto de partida | Texto | Onde a pessoa está hoje |
| Horas por semana | Número | Tempo disponível, usado nos cálculos |
| Restrições | Texto | Limites de tempo, dinheiro, equipamento e os horários disponíveis |
| Status | Status | Não iniciada, Em andamento, Pausado, Concluído |
| Progresso | Rollup | Percentual de tarefas com Status Concluído |
| Tarefas, Obstáculos, Revisões | Relação | Criadas automaticamente pelas relações bidirecionais |

### Plano de ação

| Propriedade | Tipo | Função |
|---|---|---|
| Tarefa | Título | Ação concreta, começando com verbo |
| Fase | Selecionar | Etapa do plano |
| Prazo | Data | Data limite da tarefa |
| Tempo estimado (h) | Número | Horas previstas |
| Prioridade | Selecionar | Alta, Média ou Baixa |
| Status | Status | Não iniciada, Em andamento, Concluído |
| Objetivo | Relação (limite de 1) | Objetivo ao qual a tarefa pertence |
| Blocos de rotina, Revisões | Relação | Lado de volta das relações com Rotina e Acompanhamento |

### Rotina

A Rotina funciona como a **semana-modelo** da pessoa: um bloco por horário fixo. Cada bloco fica ligado às tarefas da semana atual, e a revisão semanal troca essas tarefas. Assim a base não vira uma lista enorme de datas.

| Propriedade | Tipo | Função |
|---|---|---|
| Bloco | Título | Dia mais o tipo de trabalho, por exemplo "Sábado: prática" |
| Dia da semana | Selecionar | Dia do bloco |
| Horário | Texto | Início e fim |
| Duração (h) | Número | Horas do bloco |
| Tarefa | Relação (sem limite) | Tarefas da semana; uma tarefa grande pode ocupar vários blocos |

### Obstáculos

| Propriedade | Tipo | Função |
|---|---|---|
| Obstáculo | Título | O que pode atrapalhar |
| Chance | Selecionar | Baixa, Média ou Alta |
| Impacto | Selecionar | Baixo, Médio ou Alto |
| Sinal de alerta | Texto | Como perceber na prática que está acontecendo |
| Alternativa | Texto | O que fazer, sem criar horários novos |
| Status | Status | Previsto, Aconteceu, Resolvido |
| Objetivo | Relação (limite de 1) | Objetivo afetado |

![Status personalizado da base Obstáculos](imagens/12a-obstaculos-status.png)

### Acompanhamento

| Propriedade | Tipo | Função |
|---|---|---|
| Revisão | Título | "Semana de" mais a data |
| Data da revisão | Data | Quando a revisão foi feita |
| Horas dedicadas | Número | Horas reais da semana |
| O que funcionou | Texto | Aprendizado positivo |
| O que travou | Texto | Dificuldades da semana |
| Ajuste para o próximo período | Texto | O que muda na semana seguinte |
| Objetivo | Relação (limite de 1) | Objetivo revisado |
| Tarefas revisadas | Relação (sem limite) | Tarefas analisadas na revisão |

### Relações e cálculo do Progresso

As relações foram criadas como bidirecionais, para cada lado mostrar o outro. Nas relações com Objetivos usei limite de 1 página, porque cada tarefa, obstáculo ou revisão pertence a um objetivo só.

![Relação bidirecional](imagens/01b-relacao-bidirecional.png)

O Progresso é um Rollup: olha a relação Tarefas, lê o Status de cada uma e calcula o percentual no grupo Concluído. Testei com uma tarefa de teste: Concluído mostrou 100%, Não iniciada voltou para 0%.

![Configuração do Rollup](imagens/01c-rollup-progresso-config.png)

![Teste do Rollup](imagens/01d-rollup-progresso-teste.png)

---

## Habilidades

Todas as habilidades seguem a mesma estrutura:

- **Descrição:** quando a IA deve usar a habilidade. É o que permite ao Notion escolher a habilidade certa.
- **Passos:** o método, em ordem.
- **Regras:** o que a habilidade não deve fazer, incluindo o que é papel de outra habilidade.
- **Formato da resposta:** como a resposta aparece no chat.

E todas compartilham três decisões:

1. **Pedir confirmação antes de gravar.** A IA mostra a proposta em tabela e só registra depois do "confirmo".
2. **Juntar perguntas numa mensagem só.** Economiza o limite de uso da IA e evita o vai e vem.
3. **Não inventar.** Se falta informação, a habilidade pergunta. Se depende de conteúdo oficial (programa de prova, edital), ela cria uma tarefa para a pessoa consultar a fonte.

| # | Habilidade | O que faz | Base que preenche |
|---|---|---|---|
| 1 | Esclarecer e registrar objetivo | Pergunta o que falta até o objetivo ficar mensurável, confere se o prazo é realista e registra | Objetivos |
| 2 | Transformar objetivo em plano de ação | Divide o objetivo em fases e tarefas com prazo, horas e prioridade, dentro do tempo disponível | Plano de ação |
| 3 | Adaptar o plano à rotina | Cria os blocos fixos da semana e liga cada bloco às tarefas da semana, respeitando a energia de cada horário | Rotina |
| 4 | Antecipar obstáculos e definir alternativas | Prevê obstáculos em quatro frentes (tempo, recursos, conhecimento, motivação) e, quando um acontece, marca e indica a alternativa | Obstáculos |
| 5 | Revisar o progresso | Compara planejado e realizado, ajusta o plano se houver atraso, registra a revisão e prepara a semana seguinte | Acompanhamento, e atualiza todas as outras |

---

## Instruções aplicadas

Abaixo estão as instruções finais de cada habilidade, já com os ajustes feitos nos testes.

<details>
<summary><strong>1. Esclarecer e registrar objetivo</strong></summary>

**Descrição:** Use quando a pessoa trouxer um objetivo novo, vago ou incompleto, de estudo, carreira ou negócio. Faz as perguntas que faltam até o objetivo ficar específico e registra na base Objetivos do Planner.

```
## Passos
1. Leia o que a pessoa escreveu e veja quais destes itens já estão claros: objetivo, critério de sucesso, prazo final, motivo, ponto de partida, horas por semana e restrições.
2. Pergunte só o que falta, tudo numa única mensagem, com no máximo 5 perguntas.
3. Se o objetivo estiver vago (ex.: "aprender inglês"), proponha 2 versões mensuráveis e peça para a pessoa escolher uma.
4. Confira se é realista: compare as horas por semana e as semanas até o prazo com o tamanho do objetivo. Se parecer apertado, diga isso e sugira ajustar o prazo ou o escopo.
5. Mostre um resumo em tabela com os sete itens e peça confirmação.
6. Só depois da confirmação, crie uma página na base de dados Objetivos, que fica dentro da página Planner de Objetivos, preenchendo Objetivo, Critério de sucesso, Prazo final, Motivo, Ponto de partida, Horas por semana e Restrições, com Status "Não iniciada".

## Regras
- Sirva para qualquer área. Não suponha que o objetivo é de estudo.
- Não invente dados. Se faltar uma informação, pergunte.
- Não preencha Progresso, porque ele é calculado pelo Planner.
- Não crie tarefas. Isso é papel da habilidade de plano de ação.

## Formato da resposta
Português do Brasil, frases curtas, sem jargão. Perguntas numeradas. Resumo final em tabela de duas colunas: Item e Resposta.
```

![Página da habilidade 1](imagens/02-habilidade-1-pagina.png)

</details>

<details>
<summary><strong>2. Transformar objetivo em plano de ação</strong></summary>

**Descrição:** Use quando já existir um objetivo registrado na base Objetivos e a pessoa pedir um plano, etapas ou tarefas para alcançá-lo. Divide o objetivo em fases e tarefas com prazo, tempo estimado e prioridade, e registra na base Plano de ação.

```
## Passos
1. Identifique o objetivo. Se a pessoa não disser qual, e só houver um objetivo com Status "Não iniciada" ou "Em andamento", use esse. Leia a página dele na base de dados Objetivos (dentro da página Planner de Objetivos): critério de sucesso, prazo final, ponto de partida, horas por semana e restrições.
2. Calcule as horas disponíveis: semanas até o prazo final vezes horas por semana. Reserve 15% como folga para imprevistos e use só o restante no plano.
3. Divida o caminho entre o ponto de partida e o critério de sucesso em 3 a 6 fases. A última fase é sempre de verificação (simulado, teste, entrega ou apresentação).
4. Em cada fase, crie de 2 a 4 tarefas. Cada tarefa começa com um verbo, tem resultado concreto e leva no máximo o número de horas por semana da pessoa. No total, no máximo 15 tarefas. Inclua as tarefas práticas necessárias para o critério de sucesso, como inscrição, agendamento ou envio de documentos.
5. Dê prazos em ordem, do início ao fim, sem passar do prazo final. A soma das horas deve ficar entre 80% e 100% das horas disponíveis depois da folga.
6. Marque a prioridade: Alta se sem a tarefa o critério de sucesso não é atingido, Média se ajuda bastante, Baixa se é complementar.
7. Mostre o plano em tabela e peça confirmação.
8. Só depois da confirmação, crie uma página para cada tarefa na base de dados Plano de ação (dentro da página Planner de Objetivos), preenchendo Tarefa, Fase, Prazo, Tempo estimado (h), Prioridade, Status "Não iniciada" e a relação Objetivo com o objetivo do passo 1.

## Regras
- Sirva para qualquer área: estudo, carreira ou negócio.
- Respeite as restrições do objetivo. Exemplo: se só pode usar material gratuito, não sugira cursos pagos.
- Não invente conteúdo oficial que você não conhece com certeza (programa de prova, edital, regra de órgão). Nesses casos, crie uma tarefa para a pessoa consultar a fonte oficial.
- Não crie blocos de rotina nem obstáculos. Isso é papel de outras habilidades.

## Formato da resposta
Português do Brasil, frases curtas, sem jargão. Primeiro, uma linha com horas disponíveis, folga e horas planejadas. Depois, tabela com as colunas Fase, Tarefa, Prazo, Horas e Prioridade.
```

![Regras da habilidade 2](imagens/07b-habilidade-2-pagina-regras.png)

</details>

<details>
<summary><strong>3. Adaptar o plano à rotina</strong></summary>

**Descrição:** Use quando o objetivo já tiver tarefas no Plano de ação e a pessoa quiser saber quando fazer cada uma durante a semana. Cria os blocos fixos de tempo na base Rotina a partir dos dias e horários disponíveis e liga cada bloco às tarefas da semana atual.

```
## Passos
1. Identifique o objetivo. Se a pessoa não disser qual, e só houver um objetivo com Status "Não iniciada" ou "Em andamento", use esse. Leia a página dele na base de dados Objetivos (dentro da página Planner de Objetivos) e procure os dias e horários disponíveis em Restrições e Horas por semana. Se não encontrar, pergunte.
2. Crie um bloco para cada horário fixo da semana. O nome do bloco é o dia mais o tipo de trabalho, por exemplo "Terça: prática".
3. Defina o tipo de trabalho de cada bloco pela energia provável: blocos curtos ou depois do trabalho ficam com atividades leves (revisão, exercícios, ajustes); blocos longos ou pela manhã ficam com o que exige mais concentração (conteúdo novo, projeto).
4. Ligue cada bloco às tarefas da semana atual: as tarefas da base Plano de ação que não estão concluídas e têm o prazo mais próximo. Se uma tarefa tiver mais horas que um bloco, divida entre os blocos da semana.
5. Confira se a soma das durações dos blocos é igual às horas por semana. Se as tarefas da semana passarem desse total, avise e diga qual tarefa fica para a semana seguinte.
6. Mostre a rotina em tabela e peça confirmação.
7. Só depois da confirmação, crie uma página para cada bloco na base de dados Rotina (dentro da página Planner de Objetivos), preenchendo Bloco, Dia da semana, Horário, Duração (h) e a relação Tarefa com as tarefas da semana. Em Dia da semana, use o nome do dia (Segunda, Terça, Quarta, Quinta, Sexta, Sábado ou Domingo). Se essa opção ainda não existir, crie.

## Regras
- Sirva para qualquer área: estudo, carreira ou negócio.
- Use só os dias e horários que a pessoa informou. Nunca crie horário novo.
- Não mude prazos nem tarefas do Plano de ação.
- Não crie obstáculos nem revisões. Isso é papel de outras habilidades.

## Formato da resposta
Português do Brasil, frases curtas, sem jargão. Tabela com as colunas Bloco, Dia, Horário, Duração, Tarefa e O que fazer. No fim, uma linha com o total de horas da semana.
```

![Página da habilidade 3](imagens/09-habilidade-3-pagina-parte1.png)

</details>

<details>
<summary><strong>4. Antecipar obstáculos e definir alternativas</strong></summary>

**Descrição:** Use quando o objetivo já tiver plano e rotina e a pessoa quiser se preparar para o que pode dar errado, ou quando ela contar um imprevisto. Lista os obstáculos prováveis com sinal de alerta e alternativa, e registra na base Obstáculos.

```
## Passos
1. Identifique o objetivo. Se a pessoa não disser qual, e só houver um objetivo com Status "Não iniciada" ou "Em andamento", use esse. Leia a página dele na base de dados Objetivos, as tarefas ligadas a ele na base Plano de ação e os blocos da base Rotina (todas dentro da página Planner de Objetivos).
2. Se a pessoa contar algo que já aconteceu, procure o obstáculo correspondente na base Obstáculos, mude o Status para "Aconteceu" e diga qual é a alternativa. Se ele não existir, crie seguindo os passos abaixo.
3. Procure obstáculos em quatro frentes: tempo (rotina interrompida), recursos (equipamento, dinheiro, acesso), conhecimento (tarefas difíceis para o ponto de partida da pessoa) e motivação (cansaço, desânimo, prazo longo). Cada obstáculo precisa vir de algo escrito no Planner ou dito pela pessoa.
4. Escolha de 4 a 6 obstáculos. Para cada um, marque Chance (Baixa, Média ou Alta) e Impacto (Baixo, Médio ou Alto). Se essas opções ainda não existirem, crie.
5. Escreva um sinal de alerta observável, que a pessoa consiga perceber na prática. Exemplo: "perder dois blocos na mesma semana", e não "sentir-se atrasada".
6. Escreva uma alternativa concreta que respeite as restrições e use só os horários que já existem na Rotina. Exemplos: trocar o conteúdo de um bloco, fazer uma versão mais leve da tarefa, reduzir o escopo de uma tarefa de prioridade Baixa ou Média.
7. Ordene do mais grave para o menos grave, considerando chance e impacto juntos.
8. Mostre os obstáculos em tabela e peça confirmação.
9. Só depois da confirmação, crie uma página para cada obstáculo na base de dados Obstáculos (dentro da página Planner de Objetivos), preenchendo Obstáculo, Chance, Impacto, Sinal de alerta, Alternativa, Status "Previsto" e a relação Objetivo.

## Regras
- Sirva para qualquer área: estudo, carreira ou negócio.
- Não invente obstáculos de fora do contexto da pessoa.
- Não crie horários novos e não mude tarefas nem prazos. Se uma alternativa exigir mudança no plano, diga isso; a mudança é feita na revisão de progresso.
- Respeite as restrições. Se a pessoa só pode usar material gratuito, nenhuma alternativa pode depender de algo pago.

## Formato da resposta
Português do Brasil, frases curtas, sem jargão. Tabela com as colunas Obstáculo, Chance, Impacto, Sinal de alerta e Alternativa.
```

![Página da habilidade 4](imagens/12-habilidade-4-pagina-parte1.png)

</details>

<details>
<summary><strong>5. Revisar o progresso</strong></summary>

**Descrição:** Use no fim de cada semana ou quando a pessoa pedir para ver como está o objetivo. Compara o planejado com o realizado, registra a revisão na base Acompanhamento, atualiza tarefas e obstáculos e prepara a rotina da semana seguinte.

```
## Passos
1. Identifique o objetivo. Se a pessoa não disser qual, e só houver um objetivo com Status "Não iniciada" ou "Em andamento", use esse. Leia a página dele na base de dados Objetivos e os itens ligados a ele nas bases Plano de ação, Rotina e Obstáculos (todas dentro da página Planner de Objetivos).
2. Pergunte, numa única mensagem, só o que ainda não está no Planner nem foi dito: quais tarefas terminou, quantas horas dedicou, o que funcionou e o que travou.
3. Compare o planejado com o realizado: horas dedicadas contra horas por semana, tarefas concluídas contra tarefas da semana, e horas que faltam (soma das tarefas não concluídas) contra semanas até o prazo final. Diga com números se a pessoa está no ritmo, adiantada ou atrasada.
4. Se estiver atrasada, proponha de 1 a 2 ajustes, nesta ordem de preferência: usar a folga, reduzir o escopo de tarefas de prioridade Baixa ou Média, mover prazos de tarefas sem passar do prazo final. Se nada disso couber, diga isso com franqueza e sugira rever o prazo final do objetivo.
5. Para cada obstáculo com Status "Aconteceu", pergunte se já foi resolvido.
6. Prepare a semana seguinte: escolha as próximas tarefas não concluídas, pela ordem de prazo, para os blocos da Rotina.
7. Mostre o resumo e peça confirmação.
8. Só depois da confirmação:
   - crie uma página na base de dados Acompanhamento com Revisão ("Semana de" mais a data do primeiro dia da semana), Data da revisão (hoje), Horas dedicadas, O que funcionou, O que travou, Ajuste para o próximo período, a relação Objetivo e a relação Tarefas revisadas com as tarefas da semana;
   - mude para "Concluído" o Status das tarefas que a pessoa terminou;
   - aplique os ajustes de prazo aprovados no Plano de ação;
   - troque a relação Tarefa dos blocos da Rotina pelas tarefas da semana seguinte;
   - mude para "Resolvido" os obstáculos que a pessoa disse que foram resolvidos;
   - se o Status do objetivo for "Não iniciada" e alguma tarefa foi concluída, mude para "Em andamento".

## Regras
- Sirva para qualquer área: estudo, carreira ou negócio.
- Não invente horas nem tarefas concluídas. Se a pessoa não informar, pergunte.
- Não crie horários novos e não apague tarefas. Para reduzir escopo, edite o nome e as horas da tarefa.
- Seja direta sobre atraso, sem dramatizar e sem amenizar.

## Formato da resposta
Português do Brasil, frases curtas, sem jargão. Primeiro, tabela com as colunas Indicador, Planejado e Realizado. Depois, os ajustes numerados. Por último, tabela com a rotina da semana seguinte: Bloco e Tarefa.
```

![Página da habilidade 5](imagens/16-habilidade-5-pagina-parte1.png)

</details>

### Ajustes feitos nos testes

Testar cada habilidade com o objetivo da Camila mostrou três falhas nas instruções originais. Cada uma virou uma correção:

| Habilidade | O que aconteceu no teste | Causa | Ajuste |
|---|---|---|---|
| 2. Plano de ação | O plano somou 41 horas, quando a Camila tinha cerca de 92 disponíveis | Duas regras brigavam: no máximo 15 tarefas e no máximo 3 horas por tarefa limitavam o plano a 45 horas | Tarefa pode ter até as horas semanais da pessoa, e a soma precisa ficar entre 80% e 100% do tempo disponível |
| 2. Plano de ação | Não havia tarefa para agendar o exame | A instrução não falava de tarefas administrativas | Incluir tarefas práticas como inscrição, agendamento e envio de documentos |
| 3. Rotina | Os blocos foram criados com Dia da semana vazio | O campo é do tipo Selecionar e ainda não tinha opções | Instrução para usar o nome do dia e criar a opção se não existir (aplicada também na habilidade 4, antes de dar problema) |

Plano antes do ajuste (41 horas):

![Plano v1](imagens/06a-habilidade-2-plano-v1-parte1.png)

Plano depois do ajuste (81 horas, com agendamento do exame):

![Plano v2](imagens/06b-habilidade-2-plano-v2-parte1.png)

![Plano v2 continuação](imagens/06b-habilidade-2-plano-v2-parte2.png)

---

## Demonstração: certificação PL-300

**Persona fictícia:** Camila Rocha, 31 anos, auxiliar administrativa numa clínica odontológica. Quer ser aprovada no exame Microsoft PL-300 (Power BI Data Analyst) até 31/03/2027 para se candidatar a vagas de analista de dados júnior. Sabe Excel (PROCV, filtros, tabela dinâmica), mas nunca usou Power BI nem DAX. Tem 6 horas por semana: terça e quinta das 20h às 21h30 e sábado das 9h às 12h. Trabalha das 8h às 17h, cuida sozinha do filho de 5 anos, tem um notebook antigo e só pode usar material gratuito.

### 1. Esclarecer e registrar o objetivo

A mensagem inicial foi vaga de propósito: "Quero tirar a certificação de Power BI para conseguir vaga de analista de dados. Trabalho das 8h às 17h e cuido sozinha do meu filho de 5 anos."

A habilidade não perguntou o motivo nem a rotina de trabalho, que já estavam na mensagem. Juntou o resto em cinco perguntas e, como "certificação de Power BI" era vago, ofereceu opções mensuráveis:

![Perguntas da habilidade 1](imagens/03-habilidade-1-perguntas.png)

Depois das respostas, conferiu sozinha se o prazo era realista (18 semanas, cerca de 108 horas) e mostrou o resumo para confirmação:

![Resumo da habilidade 1](imagens/04-habilidade-1-resumo.png)

Após o "confirmo", o objetivo foi registrado na base Objetivos:

![Objetivo registrado](imagens/05-habilidade-1-registro-parte1.png)

![Objetivo registrado, continuação](imagens/05-habilidade-1-registro-parte2.png)

### 2. Transformar em plano de ação

Com a instrução ajustada, o plano ficou com 15 tarefas em cinco fases, somando 81 horas (cerca de 88% do tempo disponível depois da folga). Antes de confirmar, pedi para antecipar o agendamento do exame para 9 de janeiro, porque perto da data pode faltar vaga. As tarefas foram registradas e ordenadas por prazo:

![Plano registrado](imagens/08-habilidade-2-registro.png)

![Tabela Plano de ação](imagens/08b-plano-de-acao-tabela.png)

### 3. Adaptar à rotina

A habilidade criou três blocos fixos e começou pela próxima semana completa (1 a 5 de dezembro), já que o teste foi feito numa quarta-feira. As 4 horas da primeira tarefa couberam na semana, e da configuração do Power BI entraram 2 horas, com o aviso de que as outras 3 ficavam para a semana seguinte. Os blocos noturnos ficaram com leitura e escolha de material, e o sábado de manhã, que é o bloco mais longo, com a parte prática:

![Proposta de rotina](imagens/10-habilidade-3-rotina.png)

![Tabela Rotina](imagens/11b-rotina-tabela.png)

![Blocos ligados às tarefas](imagens/11c-rotina-tarefas-ligadas.png)

### 4. Antecipar obstáculos

A primeira proposta trouxe cinco obstáculos, mas nenhum da frente de motivação, que o passo 3 exige. Pedi a inclusão e a habilidade acrescentou o cansaço nos blocos noturnos depois do trabalho:

![Obstáculos propostos](imagens/13-habilidade-4-obstaculos-parte1.png)

![Obstáculos registrados](imagens/14b-obstaculos-tabela-parte1.png)

Depois simulei um imprevisto: "Meu filho ficou doente e perdi os blocos de terça e quinta desta semana. O que eu faço?". A habilidade encontrou o obstáculo certo, mudou o Status para Aconteceu e indicou a alternativa usando o bloco de sábado, sem criar horário novo:

![Imprevisto](imagens/15-habilidade-4-imprevisto.png)

### 5. Revisar o progresso

A revisão simulou o fim da semana de 1 a 5 de dezembro: dois blocos perdidos, 3 horas estudadas no sábado e a primeira tarefa concluída. A habilidade mostrou que a Camila fez metade das horas, mas continua no ritmo: faltam 77 horas, cerca de 4,3 por semana até o prazo, abaixo das 6 que ela tem. Também redistribuiu a semana seguinte, colocando as 5 horas da configuração do Power BI nos três blocos e 1 hora de Power Query no sábado:

![Revisão](imagens/17-habilidade-5-revisao-parte1.png)

![Rotina da semana seguinte](imagens/17-habilidade-5-revisao-parte2.png)

Com a confirmação, uma única conversa atualizou as cinco bases:

![Registro da revisão](imagens/18-habilidade-5-registro.png)

A revisão ficou salva no Acompanhamento:

![Acompanhamento](imagens/18b-acompanhamento-tabela-parte1.png)

![Acompanhamento, continuação](imagens/18b-acompanhamento-tabela-parte2.png)

A primeira tarefa passou para Concluído, saiu da rotina, e a tarefa seguinte foi ligada aos três blocos:

![Plano de ação após a revisão](imagens/19-plano-de-acao-apos-revisao-parte1.png)

![Relações após a revisão](imagens/19-plano-de-acao-apos-revisao-parte2.png)

O obstáculo de interrupção fechou o ciclo Previsto, Aconteceu, Resolvido:

![Obstáculos após a revisão](imagens/20-obstaculos-apos-revisao-parte1.png)

E o objetivo passou para Em andamento, com o Progresso calculado em 6,67% (1 de 15 tarefas):

![Objetivo após a revisão](imagens/21-objetivos-apos-revisao-parte2.png)

> Observação: como o teste foi feito em 26/11/2026, a revisão da semana de 1 a 5 de dezembro é uma simulação. Por isso a Data da revisão aparece como 26/11.

---

## Próximos passos

- Levar as habilidades para o ChatGPT ou para o Claude, conectando o Planner pelo Notion, sem copiar e colar.
- Agendar no ChatGPT uma revisão semanal que leia os objetivos ativos e prepare a semana seguinte.
- Integrar a Rotina ao Google Agenda.
- Testar o método com um objetivo de carreira e outro de negócio, para confirmar que as habilidades funcionam fora do estudo.
