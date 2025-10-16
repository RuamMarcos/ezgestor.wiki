# Gerenciamento do Projeto e Metodologia

Esta página descreve a abordagem de gerenciamento utilizada no desenvolvimento do EzGestor, detalhando a metodologia ágil e o plano de desenvolvimento que guiou a construção do produto, desde a fundação até a entrega de valor gerencial.

---

## 1. Metodologias Ágeis (Scrum & Kanban)

O projeto foi conduzido utilizando um Híbrido Ágil, combinando elementos do **Scrum** para o planejamento macro e do **Kanban** para o gerenciamento do fluxo de trabalho diário.

* **Scrum:** A estrutura de desenvolvimento foi organizada em **Sprints**, que correspondem às quatro iterações planejadas. Cada iteração tinha um objetivo claro, um conjunto de requisitos a serem entregues (valor) e um prazo definido (duas semanas), permitindo foco e medição de progresso.
* **Kanban:** Para a execução das tarefas dentro de cada Sprint, utilizamos um quadro Kanban para visualizar o fluxo de trabalho (Ex: *A Fazer, Em Andamento, Concluído*). Isso nos deu flexibilidade para gerenciar as tarefas do dia a dia e identificar gargalos rapidamente.

Essa abordagem nos permitiu manter a estrutura e o planejamento do Scrum, ao mesmo tempo em que aproveitamos a flexibilidade e a gestão visual do Kanban para otimizar a execução.

---

## 2. Planejamento de Desenvolvimento (4 Iterações)

O desenvolvimento foi dividido em quatro iterações de duas semanas cada, com cada uma focada em entregar um conjunto coeso de funcionalidades e valor para o usuário final.

### Iteração 1 (Semanas 1-2): Fundação e Acesso Unificado

* **Objetivo:** Estabelecer o núcleo do sistema, permitindo que um novo usuário crie sua conta e acesse o ecossistema a partir de qualquer uma das plataformas (Web & Mobile).
* **Valor Entregue:**
    * **Backend:** API de autenticação robusta para cadastro e login.
    * **Banco de Dados:** Esquema inicial com as tabelas `Empresas`, `Usuarios`, `Planos` e `Assinaturas`.
    * **Versão Web:** Telas funcionais para o fluxo de cadastro, login e um dashboard básico.
    * **Versão Mobile:** Telas nativas para o mesmo fluxo de cadastro e login, garantindo acesso unificado.

### Iteração 2 (Semanas 3-4): Gestão de Cadastros Essenciais

* **Objetivo:** Permitir que o usuário popule o sistema com os dados fundamentais do seu negócio, tornando a ferramenta útil para consulta e organização.
* **Valor Entregue:**
    * **Backend:** API com funcionalidades completas de CRUD para Produtos e Clientes.
    * **Banco de Dados:** Implementação das tabelas `Produtos` e `Clientes`.
    * **Versão Web:** Interface completa para gerenciar o catálogo de produtos e a lista de clientes.
    * **Versão Mobile:** Telas otimizadas para a gestão rápida de produtos e clientes no celular.

### Iteração 3 (Semanas 5-6): Operação de Vendas Multicanal

* **Objetivo:** Implementar a funcionalidade mais crítica do sistema: o registro de vendas, garantindo consistência entre as plataformas.
* **Valor Entregue:**
    * **Backend:** API transacional para processar vendas, com baixa automática de estoque e criação de lançamento financeiro.
    * **Banco de Dados:** Implementação das tabelas `Vendas`, `ItensVenda` e `LancamentosFinanceiros`.
    * **Versão Web:** Interface de Ponto de Venda (PDV) funcional.
    * **Versão Mobile:** Interface de vendas simplificada e ágil, com sincronização em tempo real com a plataforma web.

### Iteração 4 (Semanas 7-8): Visão Gerencial e Administração

* **Objetivo:** Entregar ao usuário as ferramentas para visualizar a saúde do seu negócio e administrar sua conta, completando o ciclo de valor da aplicação.
* **Valor Entregue:**
    * **Backend:** APIs para agregar dados e alimentar o dashboard (receita, estoque baixo) e para gerenciar múltiplos usuários.
    * **Versão Web:** Dashboard interativo com KPIs, tela de fluxo de caixa e gestão de funcionários.
    * **Versão Mobile:** Dashboard com visualização otimizada dos KPIs, consulta ao fluxo de caixa e funcionalidade para convidar novos usuários.