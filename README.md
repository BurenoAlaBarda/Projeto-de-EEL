# Projeto-de-EEL
Trabalho de Engenharia de Software
# Sistema de Controle de Estoque e Reposição de Remédios em Farmácia

Repositório do projeto da disciplina de Engenharia de Software, contendo a proposta inicial informal, a análise de valor segundo a Pirâmide de Valor B2C (Bain & Company) e os artefatos de levantamento de requisitos.

## Links do Projeto

* **Repositório GitHub:** https://github.com/BurenoAlaBarda/Projeto-de-EEL
* **Página do Projeto (GitHub Pages):** https://burenoalabarda.github.io/Projeto-de-EEL/
* **Planilha de Partes Interessadas e Histórias do Usuário:** [EEL - Histórias do Usuário - Estoque da Farmácia](https://docs.google.com/spreadsheets/d/1uUE66sj2eQmziT2N1bnhJTa38Tj7znhM2Af1VJexwDQ/edit?usp=sharing)
* **Planilha de Partes Interessadas e Histórias do Usuário:** [Trabalho EEL - Partes Interessadas - Estoque da Farmácia](https://docs.google.com/spreadsheets/d/1RhQdKthz9jFh3VWLYBJOSd6CiFFX-BEAe5cSA0YClsU/edit?usp=sharing)

---

## 1. Proposta Inicial Informal

### Cenário Atual e Problema
O processo de trabalho atual na farmácia inicia quando o cliente chega ao balcão para comprar um medicamento e o atendente consulta o preço e a disponibilidade no sistema de vendas. Quando o remédio não está na prateleira, o atendente precisa deslocar-se até o estoque físico para verificar se há unidades na reserva. Caso não exista reserva, o cliente sai sem o produto, gerando perda de venda. Quando há unidades no depósito, a reposição é feita manualmente e anotada de forma visual em um caderno de papel — um procedimento lento, sujeito a falhas humanas e realizado apenas ao final do expediente.

Como consequência, medicamentos permanecem em falta nas prateleiras por longos períodos sem que a equipe perceba que o estoque mínimo foi atingido. Além disso, por não haver integração entre as anotações em papel e o sistema, o gerente só identifica a necessidade de compra ao elaborar o pedido semanal, resultando na compra de itens desnecessários ou no esquecimento de medicamentos urgentes. Essa desconexão entre venda, baixa de estoque e aviso de reposição provoca perda de vendas, insatisfação de clientes e prejuízos com medicamentos vencidos esquecidos no fundo das prateleiras.

### Solução Proposta
Propõe-se o desenvolvimento de um **Sistema de Controle de Estoque e Reposição de Remédios em Farmácia** capaz de automatizar a operação diária em tempo real. O sistema deve:

1. **Registrar cada venda com baixa automática** no lote correspondente do estoque no instante em que a operação ocorre.
2. **Gerar alertas automáticos de necessidade de reposição** sempre que a quantidade de um medicamento atingir um nível mínimo pré-definido.
3. **Fornecer ao gerente um relatório em tempo real de produtos em falta**, separando o que demanda compra urgente junto aos distribuidores do que exige apenas reposição interna da reserva para a gôndola.
4. **Notificar o estoquista e o repositor** na chegada de novos lotes ao depósito, orientando a reposição física nas prateleiras (priorizando lotes com validade mais próxima) e registrando a baixa dessa movimentação interna.
5. **Garantir rastreabilidade e controle de validade**, assegurando conformidade regulatória e evitando que o cliente saia sem o medicamento por falha de controle interno.

---

## 2. Análise de Valor — Pirâmide de Valor B2C (Bain & Company)

### Por que a escolha do modelo B2C?
Foi escolhida a **Pirâmide de Valor B2C (*Business-to-Consumer*)** porque o propósito central da farmácia — e a razão pela qual o controle de estoque existe — é atender com agilidade, segurança e disponibilidade o **consumidor final (cliente/paciente)** que chega ao balcão em busca de um medicamento. Todo o fluxo automatizado de consulta, baixa em tempo real e reposição de prateleiras foi projetado para eliminar a perda de vendas no atendimento ao público e garantir que o paciente encontre o remédio certo, dentro da validade e sem espera.

Abaixo estão os tipos de valor entregues ao cliente final em cada uma das quatro camadas da Pirâmide B2C e a justificativa de cada escolha:

### Camada 1 — Valores Funcionais (*Functional*)
* **Economiza Tempo (*Saves Time*):**
  * **Por que foi escolhido:** Com o saldo atualizado em tempo real no sistema de vendas, o cliente recebe resposta imediata no balcão sobre preço e disponibilidade do medicamento, eliminando o tempo de espera enquanto o atendente procura manualmente no depósito físico.
* **Evita Aborrecimentos (*Avoids Hassles*):**
  * **Por que foi escolhido:** A reposição automática e os alertas de estoque mínimo evitam que a prateleira fique vazia ou que o consumidor precise percorrer outras farmácias por falha de controle interno.
* **Qualidade (*Quality*):**
  * **Por que foi escolhido:** O controle rigoroso por lote e validade (priorizando os lotes de vencimento mais próximo e bloqueando itens vencidos) assegura que o cliente receba sempre um medicamento em perfeitas condições de uso.
* **Reduz Riscos (*Reduces Risk*):**
  * **Por que foi escolhido:** Impede a dispensação acidental de medicamentos vencidos e garante o cumprimento das exigências sanitárias e de retenção de receita para medicamentos controlados, protegendo a saúde do paciente.
* **Informa (*Informs*):**
  * **Por que foi escolhido:** Permite que o cliente seja informado com precisão e transparência sobre preços atualizados, disponibilidade imediata em estoque, exigência de receita médica e opções equivalentes quando necessário.

### Camada 2 — Valores Emocionais (*Emotional*)
* **Bem-estar (*Wellness*):**
  * **Por que foi escolhido:** Ao garantir que o medicamento prescrito esteja disponível no momento da compra, o sistema contribui diretamente para o alívio de sintomas, a recuperação e a manutenção da saúde do cliente.
* **Reduz Ansiedade (*Reduces Anxiety*):**
  * **Por que foi escolhido:** Clientes que procuram uma farmácia muitas vezes estão enfrentando situações de dor, doença ou urgência familiar. Encontrar o medicamento disponível de imediato reduz a insegurança e o estresse durante o atendimento.
* **Proporciona Acesso (*Provides Access*):**
  * **Por que foi escolhido:** Evita rupturas de estoque de medicamentos essenciais, garantindo ao consumidor acesso contínuo aos tratamentos de que necessita na farmácia.

### Camada 3 — Valores de Mudança de Vida (*Life Changing*)
* **Proporciona Esper
