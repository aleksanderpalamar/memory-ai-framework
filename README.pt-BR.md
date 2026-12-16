# Memory AI Framework

Memória compartilhada para continuar a mesma tarefa ao alternar entre agentes de IA como Claude Code e Codex.

[Read in English](README.md)

![Arquitetura proposta: Claude Code, Codex e outros agentes se conectam por MCP, API ou adaptadores a um framework de seis módulos que usa memória persistente compartilhada.](docs/architecture.pt-BR.svg)

> **Status:** projeto em planejamento. Ainda não há protótipo, instruções de instalação ou release.

## Por que este projeto existe

Quando troco de agente no meio de uma tarefa, preciso explicar o que já mudou, quais decisões tomei e onde parei. Hoje, peço aos agentes que anotem tudo num único `Note.md`. Funciona no começo, mas o arquivo cresce a cada sessão, cada agente precisa relê-lo e, se ele for apagado, a linha do tempo se perde.

A proposta é vincular a memória ao projeto. O agente que assume a tarefa recebe o contexto necessário para continuar, enquanto o histórico fica disponível separadamente.

## Como o framework resolve o problema do `Note.md`

A coluna do framework descreve o que está previsto no projeto, não funcionalidades já implementadas.

| Característica | `Note.md` | Framework |
| --- | --- | --- |
| Registro de atividade | Manual | Automatizado |
| Recuperação de contexto | Leitura integral | Seletiva e contextual |
| Histórico | Arquivo único | Eventos independentes |
| Crescimento | Acumulação de texto | Consolidação de memórias |
| Perda de dados | Ponto único de falha | Backups e recuperação |
| Consumo de tokens | Crescente | Controlado |
| Múltiplos agentes | Suporte limitado | Suporte nativo |
| Rastreabilidade | Manual | Automática |
| Continuidade de tarefas | Depende de instruções | Integrada ao framework |

## Arquitetura proposta

- **Agentes de IA:** Claude Code, Codex e outros agentes registram e recuperam contexto de tarefas.
- **Interface universal de comunicação:** MCP, API e adaptadores conectam os agentes à mesma camada de memória.
- **Memory Framework:** o motor de memória coordena as operações. O gerenciador de sessões acompanha as sessões, o gerenciador de contexto delimita o que pertence à tarefa, e o motor de recuperação encontra registros relevantes. A consolidação mantém os resumos úteis à medida que o histórico cresce, enquanto o controle de integridade rastreia a origem e verifica a consistência dos registros.
- **Memória persistente compartilhada:** eventos, decisões, tarefas, conhecimento e checkpoints ficam disponíveis entre sessões. Atualizar o resumo atual não apaga o histórico.

## Primeiro teste

Começar uma tarefa no Claude Code, salvar um checkpoint local e abrir o Codex no mesmo checkout. A única instrução deve ser:

> Continua de onde paramos.

O teste passa se o Codex identificar a tarefa, os arquivos envolvidos, o estado dos testes e a próxima ação sem receber um resumo manual ou reler o `Note.md` inteiro. Depois, repetir a troca no sentido inverso e verificar se outra branch fica livre do checkpoint errado.

A proposta inicial é gravar o checkpoint explicitamente, recuperá-lo ao abrir a sessão e armazená-lo localmente, com escopo por repositório, branch e tarefa. O armazenamento não deve incluir transcrições brutas nem credenciais. Sincronização, busca semântica e integração com outros agentes ficam fora desse primeiro teste.

