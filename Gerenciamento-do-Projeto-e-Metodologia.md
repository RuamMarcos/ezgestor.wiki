# Gerenciamento do Projeto e Metodologia

Esta página consolida como gerenciamos o EzGestor: a metodologia adotada, como organizamos o trabalho e o planejamento por iterações com links diretos para os relatórios. Tudo em um só lugar, claro e fácil de navegar.

---

## 1) Metodologia do Projeto (Ágil com Scrum)

Trabalhamos com metodologias ágeis, utilizando o método Scrum para planejar e inspecionar entregas em sprints curtas, e um quadro Kanban para visualizar o fluxo diário de execução.

- Sprints de 2 semanas, com objetivo claro e incremento potencialmente entregável.
- Quadro Kanban com colunas: A Fazer → Em Andamento → Em Revisão → Concluído.
- As tarefas estão organizadas como Issues no GitHub (Product Backlog e Sprint Backlog), com labels e milestones por iteração.

### Rituais do Scrum
- Sprint Planning: definição do objetivo da sprint e seleção do backlog da iteração.
- Daily Scrum: encontro rápido diário para alinhamento de impedimentos e prioridades.
- Sprint Review: demonstração do incremento e coleta de feedback.
- Retrospectiva: inspeção do processo e plano de melhorias para a próxima sprint.

### Papéis
- Product Owner: prioriza o backlog e comunica valor.
- Scrum Master: facilita o processo e remove impedimentos.
- Dev Team: multidisciplinar, responsável pelo incremento e pela qualidade técnica.

### Artefatos e Gestão
- Product Backlog e Sprint Backlog mantidos como Issues no GitHub, agrupados por milestone (iteração).
- Definition of Done (DoD): história revisada, testada e documentada no Wiki quando aplicável.

---

## 2) Planejamento e Iterações

O planejamento detalhado do projeto (requisitos, user stories e escopo por iteração) está em `concertando-readme/README.md`.

Resumo das iterações e links para os relatórios:


### Iteração 1️⃣ - Fundação, Cadastro e Acesso

-   **Valor**: Permitir que um novo usuário cadastre sua empresa, escolha o plano, faça login e acesse o sistema, estabelecendo o núcleo de autenticação e contas da plataforma.
    
-   **Objetivo**: Como novo empreendedor, desejo realizar meu cadastro completo na plataforma, incluindo a seleção do plano, para ter acesso inicial ao sistema e começar a organizar meu negócio.
    
**Requisitos**:

-   **RF01 – Autenticação de Usuário**: Implementar as telas e a lógica para cadastro e login de novos usuários.
    
-   **RF12 – Finalização de Cadastro e Pagamento**: Desenvolver o fluxo para o usuário selecionar um plano e informar os dados de pagamento para ativar a assinatura.
    
-   **RF10 – Configurações da Conta e da Empresa**: Garantir que os dados da empresa informados no cadastro sejam salvos e estruturados.
    
-   **RF02 – Dashboard Central**: Apresentar a tela principal (dashboard) estática que o usuário visualizará após o login.
  
## Relatório: 

| Feature | Autor | Revisor |
|---------|-------|---------|
| Implementação do sistema de autenticação (Login com JWT) e rotas | Ruam Marcos | Ítalo Henrik |
| Mapeamento do banco de dados (ORM) e criação dos testes unitários | Ruam Marcos | Douglas Alves |
| Desenvolvimento das telas de cadastro (Web e Mobile) | Ítalo Henrik | Marcos Freire |
| Implementação do Dashboard principal na Web | Ítalo Henrik | Ruam Marcos |
| Configuração da infraestrutura de deploy (Docker e Banco de Dados) | Luiz Felipe | Douglas Alves |
| Desenvolvimento do fluxo de seleção de plano e pagamento (Web e Mobile) | Marcos Freire | Luiz Felipe |
| Criação das Landing Pages (Web e Mobile) | Douglas Alves | Marcos Freire |
| Implementação do Dashboard principal no Mobile | Douglas Alves | Ruam Marcos |

### **Iteração 2️⃣ - Gestão de Produtos e Lançamento de Vendas**

**Valor:** Entregar o núcleo operacional do sistema, permitindo que o usuário gerencie seu catálogo de produtos e realize vendas completas, com baixa automática de estoque e cadastro simplificado de clientes no momento da transação.

**Objetivo:** Como usuário (administrador ou funcionário), desejo gerenciar meus produtos e registrar vendas de forma eficiente, para manter meu estoque atualizado e controlar as operações do dia a dia do meu negócio.

**Requisitos:**

-   **RF04 – Controle de Estoque:** Implementar a interface e a lógica para o usuário gerenciar seu catálogo de produtos (adicionar, editar, visualizar) e garantir que o sistema realize a baixa automática do estoque após cada venda.
    
-   **RF03 – Gestão de Vendas:** Desenvolver a tela de Ponto de Venda (PDV), permitindo a seleção de produtos e o registro de novas transações, incluindo o cadastro simplificado de um novo cliente durante o processo.

## Relatório: 

| Feature | Autor | Revisor |
|---------|-------|---------|
| Implementação do CRUD principal de Vendas (criação e listagem) | Ruam Marcos | Douglas Alves |
| Desenvolvimento da interface de consulta de Vendas (paginação e busca) | Douglas Alves | Luiz Felipe |
| Implementação do CRUD principal de Produtos (cadastro e listagem) | Ítalo Henrik | Ruam Marcos |
| Desenvolvimento das funcionalidades de entrada de estoque e edição de produtos | Marcos Freire | Ítalo Henrik |
| Desenvolvimento da interface de consulta de Produtos (paginação e busca) | Luiz Felipe | Marcos Freire |

### **Iteração 3️⃣ - Visão Gerencial e Controle Financeiro**

-   **Valor**: Entregar ao administrador a visão completa da saúde do negócio em tempo real e as ferramentas para um controle financeiro detalhado. Esta iteração transforma os dados operacionais (de produtos e vendas) em insights estratégicos, permitindo uma tomada de decisão baseada em métricas e não apenas em intuição.
    
-   **Objetivo**: Eu, como administrador, desejo visualizar um painel central com os principais indicadores da minha empresa e gerenciar meu fluxo de caixa de forma simples, para tomar decisões mais inteligentes sobre compras, vendas e investimentos, garantindo a estabilidade financeira do meu negócio.
    

**Requisitos**:

-   **RF02 – Dashboard Central**: Implementar o dashboard dinâmico, que se conecta ao back-end para exibir indicadores essenciais em tempo real, como receita, lucro estimado e produtos com estoque baixo.
    
-   **RF05 – Gestão Financeira**: Desenvolver o módulo de fluxo de caixa, que registrará automaticamente as "entradas" provenientes das vendas e permitirá o lançamento manual de outras entradas e saídas (contas a pagar/receber).
    
-   **RF07 – Relatórios e Análises**: Criar os primeiros endpoints de agregação de dados que servirão de base para o dashboard e futuros relatórios mais detalhados.
    
-   **RF11 – Sistema de Notificações e Alertas**: Exibir alertas importantes, como "Estoque Baixo", diretamente no dashboard principal para ações proativas.

## Relatório:  

| Feature | Autor | Revisor |
|---------|-------|---------|
| **Dashboard de KPIs:** Responsável por criar a API que agrega os indicadores principais (receita, nº de vendas, etc.) e por construir os componentes visuais (Stat Cards) para exibi-los nas telas de Dashboard da Web e Mobile. | Ruam Marcos | Italo Henrik |
| **Geração de Relatórios:** Implementar a funcionalidade de geração de relatórios em PDF no sistema. Nas telas de **Dashboard** e **Relatório Financeiro**, o botão "Gerar Relatório" deve acionar um modal onde o usuário poderá selecionar o tipo de relatório desejado. Após a seleção, o sistema deve processar os dados correspondentes e iniciar o download de um arquivo PDF. | Ruam Marcos | Italo Henrik |
| **Gráfico de Vendas no Dashboard:** Responsável pela API que fornece os dados de vendas diárias (últimos 7 dias) e pela criação e integração do componente de gráfico correspondente nas telas de Dashboard da Web e Mobile. | Douglas Alves | Marcos Freire |
| **Extrato do Fluxo de Caixa:** Responsável por criar o modelo Transaction no banco de dados, a lógica no back-end para gerar lançamentos automáticos a partir de vendas, e a tela (Web e Mobile) que lista todas as transações (o extrato). | Ítalo Henrik | Luiz Felipe |
| **Lançamentos Financeiros Manuais:** Responsável pela API que permite criar, editar e deletar transações manuais e pela implementação dos formulários e modais para essa funcionalidade na Web e no Mobile. | Marcos Freire | Ruam Marcos |
| **Gráfico de Entradas vs. Saídas:** Responsável pela API que agrega os dados de entradas e saídas do fluxo de caixa e pela criação e integração do componente de gráfico na tela de "Fluxo de Caixa" da Web e do Mobile. | Luiz Felipe | Ítalo Henrik |

## **Iteração 4️⃣ - Conformidade Fiscal, Gerenciamento Administrativo e Refinamentos Finais**

**Valor:** Entregar as funcionalidades restantes para conformidade fiscal e gerenciamento administrativo da plataforma, completando o ciclo de requisitos. Esta iteração finaliza o sistema com funcionalidades essenciais de emissão de notas fiscais, gestão de usuários, personalização e configurações avançadas, preparando a plataforma para produção.

**Objetivo:** Como administrador, desejo gerenciar todos os aspectos administrativos do sistema, incluindo a geração de notas fiscais, gestão de funcionários, configurações personalizadas e visualização de dados de assinatura, para ter total controle sobre minha empresa e cumprir com as obrigações fiscais, garantindo conformidade legal e operacional.

**Requisitos:**

- **RF06 – Emissão de Nota Fiscal Eletrônica (NF-e):** Implementar a funcionalidade completa de geração de notas fiscais a partir de vendas realizadas. O sistema deve fornecer endpoints que geram NF-e em formato digital, com possibilidade de consulta e reemissão. A interface deve incluir botões para gerar NF-e nas telas de Dashboard, Relatórios Financeiros e Fluxo de Caixa.

- **RF10 – Configurações da Conta e da Empresa:** Implementar a tela de edição completa de dados da empresa com formulário CRUD (Create, Read, Update, Delete), permitindo que o administrador mantenha informações atualizadas no banco de dados em tempo real. A tela deve ser acessível e intuitiva.

- **RF13 – Gerenciamento da Assinatura do Usuário:** Criar a tela de gerenciamento de assinatura onde o usuário possa visualizar o plano atual, dados de pagamento, histórico de faturas e realizar alterações na assinatura de forma segura.

- **RF08 – Gerenciamento de Múltiplos Usuários e Permissões:** Implementar a tela de cadastro e gerenciamento de funcionários, com funcionalidades de criar novos usuários, listar funcionários cadastrados, editar dados, desativar/ativar funcionários e controlar sessões restritas por nível de permissão.

- **RF10 (Configurações Avançadas) – Configurações Gerais:** Implementar telas de configurações gerais que permitam: ativação de tema escuro, recuperação de senha com envio de link por email, e acesso a logs do sistema com paginação e filtros.


| Feature | Autor | Revisor |
|---------|-------|---------|
| **Emissão de Nota Fiscal Eletrônica (NF-e):** Responsável por desenvolver a API que gera notas fiscais a partir de vendas realizadas e pela implementação dos botões e modais para geração de NF-e nas telas de Dashboard, Relatórios Financeiros e Fluxo de Caixa, tanto na versão Web quanto Mobile. | Ruam Marcos | Italo Henrik |
| **Edição de Dados da Empresa:** Responsável por criar o formulário CRUD completo para edição de dados da empresa, implementar a API para atualizar dados no banco de dados e integrar a funcionalidade nas telas de Configurações tanto na versão Web quanto Mobile. | Douglas Alves | Marcos Freire |
| **Gerenciamento de Assinatura do Usuário:** Responsável por implementar a tela de gerenciamento de assinatura que exibe o plano atual, dados de pagamento, histórico de faturas, e funcionalidades de alteração de plano, tanto na versão Web quanto Mobile. | Marcos Freire | Luiz Felipe |
| **Cadastro e Gerenciamento de Funcionários:** Responsável por criar a tela de listagem de funcionários, implementar o modal de cadastro com email e senha, desenvolver as APIs para CRUD de funcionários, incluindo funcionalidades de desativação e controle de sessões restritas, tanto na versão Web quanto Mobile. | Douglas Alves | Ruam Marcos |
| **Configurações Gerais - Tema Escuro/Claro:** Responsável pela implementação das funcionalidades de ativação de tema escuro, incluindo as telas de configuração e a integração com o banco de dados para persistência dessas preferências do usuário, tanto na versão Web quanto Mobile. | Luiz Felipe | Ítalo Henrik |
| **Configurações Gerais - Recuperação de Senha e Logs do Sistema:** Responsável por implementar o fluxo de recuperação de senha com envio de link por email, criar a tela de logs do sistema com listagem paginada e filtros de busca, e integrar essas funcionalidades tanto na versão Web quanto Mobile. | Marcos Freire | Douglas Alves |


---

## 3) Como acompanhamos o trabalho (Issues do GitHub)

- Cada requisito ou história de usuário vira uma Issue com critério de aceite.
- Issues recebem labels (ex.: feature, bug, docs), estimativas e são associadas a uma milestone (sprint/iteração).
- O quadro (Projects) reflete o fluxo Kanban e fornece visibilidade do progresso.

---

## 4) Ferramentas

- GitHub (Issues, Projects, Wiki) para gestão e documentação.
- Reuniões rápidas via ferramenta de videoconferência da equipe.
- Documentação de apoio nesta Wiki e no diretório `concertando-readme/`.