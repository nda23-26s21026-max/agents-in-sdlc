---
title: "Aula 3 - Modos de agente: Plan e Autopilot"
description: "Use Plan para combinar uma abordagem, Autopilot para criar a filtragem a partir de uma issue e Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando uma pequena funcionalidade ao projeto, mas mudanças maiores exigem um processo mais robusto. O GitHub Copilot CLI foi criado para trabalhar com o fluxo de desenvolvimento da organização e ajudar a construir as soluções certas da maneira certa. Nesta e nas próximas aulas, você seguirá um processo comum de desenvolvimento com agentes: começará por uma issue, criará uma funcionalidade, validará o código e o comportamento e, por fim, fará o merge no projeto.

> [!NOTE]
> Você usará a mesma conversa e branch durante o fluxo de trabalho da funcionalidade. Em geral, você usaria branches ou PRs diferentes para tipos distintos de arquivo, mas neste workshop faremos um atalho para focar nos conceitos principais.

Nesta aula, você vai:

- iniciar uma conversa do Copilot a partir de uma issue do GitHub;
- definir requisitos no modo Plan;
- implementar a funcionalidade no modo Autopilot;
- revisar o código;
- validar manualmente a funcionalidade em um navegador encaminhado.

Ao continuar, você atualizará as instruções do repositório, personalizará a skill `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar jogos por categoria e editora. A issue do backlog descreve a funcionalidade, mas decisões como combinar categorias precisam ser acordadas antes de escrever código. Use o modo Plan para decidir esses detalhes e, depois, autorize uma implementação com escopo definido pelo Autopilot.

## Contexto

A introdução de agentes de programação com IA não muda os fundamentos do desenvolvimento. A maioria das pessoas segue um fluxo semelhante:

1. Comece por uma issue registrada que descreva o trabalho.
2. Planeje o que precisa ser criado.
3. Desenvolva e revise o código.
4. Execute testes para validar o código.
5. Valide manualmente a funcionalidade.
6. Crie um pull request (PR).
7. Depois da revisão e da aprovação da integração contínua, faça merge do código.

> [!NOTE]
> Os detalhes variam de acordo com a equipe e a organização, mas a maioria dos fluxos segue alguma variação dessas etapas.

Esse processo ajuda a garantir que o código gerado por IA atenda aos requisitos e passe pelas mesmas verificações que o código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: você e o agente trabalham em conjunto. O agente sugere alterações e aguarda sua orientação antes de continuar.
- **Plan**: o agente cria primeiro um plano e não pode editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escreve código, executa testes e itera até concluir a tarefa.

Comece no modo Plan, revise o plano e use Autopilot para implementá-lo.

## Comece pela issue

Antes de iniciar o trabalho de filtragem, volte ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Volte ao Codespace. Se estiver parado, reinicie-o.
2. Confirme que o PR de avaliação por estrelas foi integrado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para exibir todas as issues.
8. Use as setas para selecionar **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à guia **Session**.

O prompt começará com `#7` (ou um número semelhante). O caractere `#` adiciona o contexto de uma issue ou pull request do GitHub.

## Planeje a funcionalidade de filtragem

O planejamento permite definir a abordagem antes de delegar a implementação. Para tarefas complexas, é recomendável reservar tempo para planejar.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar para Plan e confirme que o indicador abaixo do prompt exibe **Plan**.
2. Depois da referência à issue, digite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot explorará o projeto e definirá uma abordagem. Ele poderá fazer perguntas sobre o comportamento dos filtros; responda de acordo com suas preferências.

3. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
4. Revise o plano e peça revisões caso alguma parte não corresponda às decisões tomadas.

## Aprove o Autopilot

Com o plano revisado, implemente a funcionalidade com o Autopilot. Ele permite que o Copilot itere até considerar a tarefa concluída.

1. Selecione **Accept plan and build on autopilot (recommended)** ou uma opção com nome semelhante na sua versão.
2. Confirme que o indicador de modo abaixo do prompt exibe **Autopilot**.
3. Acompanhe o Copilot seguir o plano, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano antes. Se o Copilot informar que faltam dependências ou que há conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revise e valide a implementação

Revise o código e execute o site antes do merge.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para acessar Interactive e confirme que o indicador não exibe **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com a issue e as decisões feitas durante o planejamento.
4. Depois da revisão, pressione <kbd>Esc</kbd> para sair da exibição de diff.
5. Revise as verificações do projeto e peça ao Copilot que corrija eventuais falhas.

## Explore a nova funcionalidade

Inicie o aplicativo e abra o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste os filtros por categoria, editora e as combinações acordadas no plano.
4. Confirme se a redefinição dos filtros e os resultados vazios correspondem à issue e às decisões.
5. Volte ao Codespace e peça ao Copilot que pare o servidor de desenvolvimento iniciado.

## Resumo e próximas etapas

Você usou diferentes modos de conversa para criar e revisar uma funcionalidade. Nesta aula, você:

- iniciou uma conversa a partir de uma issue do GitHub;
- definiu requisitos no modo Plan;
- implementou a funcionalidade no modo Autopilot;
- revisou o código;
- validou a funcionalidade manualmente em um navegador encaminhado.

Em seguida, [explore as instruções personalizadas][next-lesson] para garantir que o código siga os padrões documentados.

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
