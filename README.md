Ver apresentação no Canva:
 ### https://www.canva.com/design/DAHdaz0l2aI/MqLTQve-HPJ8UlS_HqEeLA/edit
-----------------------------------------------------------------------------

## Automacao-inteligente-relat-rios-campanhas-DOOH
Automação inteligente de relatórios de campanhas DOOH


1. n8n – Orquestrador

Papel: coordenar o fluxo e não analisar nada.

Coleta de dados: ler e-mails (Gmail) e planilhas (Google Sheets) em horários agendados ou por gatilho.
Normalização: limpar, padronizar datas, moedas e nomes de colunas.
Roteamento: enviar a cada agente só os dados de que ele precisa.
Controle de execução: retry em falhas, log de cada etapa, alerta de erro.
Gatilho de aprovação: pausar o fluxo até a decisão humana (Wait/Webhook).
2. Agente IA – Performance

Objetivo: medir se os resultados estão dentro do esperado.

Cálculo de KPIs: meta vs. realizado, variação mensal/semanal, ranking.
Detecção de tendências: crescimento, queda, sazonalidade.
Identificação de outliers: valores fora do padrão.
Diagnóstico: apontar causas prováveis e áreas de melhor e pior desempenho.
Saída (JSON): kpis, tendencias, alertas, insights.
3. Agente IA – Financeiro

Objetivo: analisar a saúde financeira.

Fluxo de caixa: entradas, saídas, saldo e projeção curta.
Receitas e despesas: categorização e comparação com o período anterior.
Margens e custos: margem bruta/líquida, maiores centros de custo.
Inadimplência e pendências: contas a pagar e a receber em atraso.
Saída (JSON): resumo_financeiro, variacoes, riscos, recomendacoes.
4. Agente IA – Auditoria

Objetivo: verificar a confiabilidade dos dados e dos números dos outros agentes.

Validação de dados: campos vazios, duplicados, formatos inválidos.
Conferência cruzada: totais da planilha vs. informações dos e-mails.
Detecção de inconsistências e fraudes: lançamentos repetidos, valores atípicos, divergências.
Conformidade: checagem contra regras internas definidas.
Saída (JSON): erros, inconsistencias, nivel_de_confianca, itens_para_revisar.
5. Agente Redator / Supervisor

Objetivo: consolidar tudo em um relatório confiável.

Síntese: unir as saídas de Performance, Financeiro e Auditoria.
Resolução de conflitos: quando os agentes divergem, priorizar a Auditoria e sinalizar a divergência.
Redação executiva: resumo claro, conclusões, riscos e próximos passos.
Formatação: gerar o conteúdo para PDF, Dashboard e corpo de e-mail.
Controle de qualidade: não inventar números e citar a origem de cada dado.
Saída: relatório completo e resumo para aprovação.
6. Aprovação Humana e Entrega
Revisão: o responsável aprova, edita ou rejeita.
Se aprovado: o n8n envia por Gmail, publica o dashboard e arquiva o PDF.
Se rejeitado: volta ao Redator com os comentários.
Regras comuns a todos os agentes
Usar apenas os dados recebidos e dizer quando faltar informação.
Responder em formato estruturado (JSON), para o n8n processar.
Informar o nível de confiança de cada conclusão.
Nunca enviar nada ao cliente ou ao externo sem aprovação humana.


<img width="1280" height="640" alt="Capa do repositório@1x" src="https://github.com/user-attachments/assets/406fafb9-8240-4ff3-b31f-7260efcb7837" />


