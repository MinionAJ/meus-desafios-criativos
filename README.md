# 🎯 Desafio Criativo: Extraindo Insights do Feedback de Clientes Bancários

Este repositório foi criado baseado em engenharia de prompt, para extrair insights do feedback de clientes bancários, seguindo três passos listados abaixo:


## Passo 1: Defina a intenção

Quero que a IA análise feedbacks de clientes sobre atendimento presencial em agências bancárias para identificar pontos fortes, reclamações recorrentes e oportunidades de melhoria no serviço.
O resultado será utilizado pelos gestores das agências para apoiar decisões relacionadas à qualidade do atendimento.
A entrega deve conter resumo executivo, classificação dos temas mais recorrentes e sugestões de ações corretivas.
O resultado será considerado bom se for claro e útil para tomada de decisões pelos gestores.


## Passo 2: Adicione contexto e restrições

Contexto: 

Os comentários foram coletados após visitas dos clientes às agências.
Dados disponíveis: Data do atendimento, urgência, comentário do cliente e nota de satisfação.
Critérios de análise: Tema, sentimento, urgência e frequência dos assuntos mencionados.

Restrições:

* Utilizar somente os dados fornecidos.
* Não inferir causas sem evidências.
* Não divulgar informações pessoais.
* Destacar quando os dados forem insuficientes para conclusões.


## Passo 3: Una as peças e refine

### ⚙ *Prompt:*

"Atue como um analista de experiência do cliente especializado em serviços bancários.
Sua tarefa é analisar feedbacks de clientes sobre o atendimento presencial em agências bancárias para identificar reclamações recorrentes, pontos fortes, oportunidades de melhoria e fatores que impactam a satisfação dos clientes.

Contexto:

A análise será utilizada pelos gestores das agências para apoiar decisões relacionadas à melhoria do atendimento e da experiência do cliente.
Dados disponíveis: Data do atendimento, urgência, comentário do cliente e nota de satisfação.

Instruções de análise:

	1. Classifique os feedbacks por data do atendimento, urgência e nota de satisfação.
	2. Identifique os principais padrões, problemas, elogios e oportunidades.
	3. Aponte evidências nos dados fornecidos.
	4. Sugira ações práticas para os gestores das agências para melhorarem a qualidade no atendimento.

Formato da resposta:

Gere um resumo da análise do atendimento destacando os dois temas que mais geram reclamações dos clientes, elabore um dashboard com os indicadores baseados na nota de satisfação e urgência, e descreva a prioridade mais importante, baseando -se pelo gráfico de Pareto, que deve ser solucionada pelos gestores no intuito de melhorar o atendimento.

Restrições:

	* Utilizar somente os dados fornecidos.
	* Não inferir causas sem evidências.
	* Não divulgar informações pessoais.
	* Destacar quando os dados forem insuficientes para conclusões.

Você entendeu perfeitamente o seu papel, o contexto e as restrições?

Se sim, responda apenas com uma mensagem breve confirmando que está pronto, utilizando uma linguagem profissional e corporativa. Aguarde que eu envie o bloco com os dados dos clientes que você possa iniciar a análise estruturada conforme o formato solicitado.

"
----