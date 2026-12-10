# Canvas do projeto — Relatório de campanha DOOH
[← Visão geral](../README.md) · [Testes do assistente](testes.md)

> Agentes de IA para automação de relatório de veiculação | Exibidora de mídia DOOH (empresa fictícia).

## Visão do fluxo

```mermaid
flowchart TD
  A["Gatilho agendado ou fim da campanha"] --> B["Google Sheets"]
  B --> C["Calculista"]
  C --> D["Analista"]
  D --> E["Revisor"]
  E --> F["Relatório via Gmail"]
  C --> G["Chat de perguntas"]
```

## Contexto e usuários

### 1. Problema

- Ao fim de cada campanha, o atendimento consolida à mão inserções, telas e impactos para provar a entrega.
- O relatório atrasa e não traz recomendação.

### 2. Objetivo

- Gerar o relatório de veiculação: planejado x entregue, impactos por ambiente e praça.
- Leitura em linguagem simples e recomendações para a próxima campanha.
- Responder perguntas do atendimento no chat.

### 3. Usuários

- Executivo de atendimento da exibidora: monta, envia e responde ao cliente.
- Gerente de marketing do anunciante: confere a entrega e decide a próxima campanha.

### 4. Dores

- Trabalho manual e repetitivo.
- Atraso na entrega do relatório.
- Risco de erro de cálculo.
- Falta de recomendação.
- Linguagem técnica difícil para o anunciante.

## Solução e arquitetura

### 5. Solução (agentes)

- Calculista: usa a ferramenta Calculator do n8n para inserções, impactos, custo por mil e diferença contra o plano. Nunca calcula de cabeça.
- Analista: interpreta e recomenda, cada recomendação ligada a um número.
- Revisor: confere se cada número citado bate com a tabela.
- Chat: responde dúvidas com os dados calculados.

### 6. Dados e conhecimento

- Planilha simulada de veiculação por tela, dia e hora: planejado e entregue, fluxo estimado, custo.
- Glossário de métricas OOH.

### 7. Integrações

- Schedule Trigger
- Google Sheets
- AI Agents com Gemini
- Calculator (n8n)
- Gmail
- Base: blueprint “Relatório semanal de projetos — Sheets para Drive”

### 8. Fluxo

- Gatilho agendado ou ao fim da campanha.
- Lê a planilha.
- Calculista calcula os indicadores.
- Analista interpreta e recomenda.
- Revisor confere números x tabela.
- Relatório enviado por Gmail.
- Chat disponível para perguntas.

## Entregas e governança

### 9. Entregáveis

- Relatório de 2 campanhas enviado por e-mail.
- Chat de perguntas.
- Planilha de conferência com os resultados esperados.

### 10. Critérios de sucesso

- 100% dos indicadores do relatório iguais aos da planilha de conferência.
- Cada recomendação ligada a um número.
- Relatório pronto em menos de 5 minutos.

### 11. Riscos e salvaguardas

- Dado faltante ou inconsistente: validar antes de calcular e avisar.
- IA inventar número: só o Calculator calcula; o Revisor barra divergência.
- Envio errado: aprovação do atendimento antes do Gmail (opcional).
- Fluxo é estimativa: deixar explícito no relatório.

### 12. Fora do escopo

- Integração com sistemas reais de mídia.
- Dados reais de público e medição auditada.
- O trabalho usa dados simulados.
