# Arquitetura e Modelagem (Design)

Nesta página, detalhamos a estrutura fundamental do sistema EzGestor, apresentando tanto o modelo de dados quanto o design de software. As descrições a seguir foram extraídas do documento de design do projeto.

---

## 1. Diagrama de Entidade-Relacionamento (DER)

Este diagrama define a estrutura das tabelas do banco de dados, seus campos e como elas se conectam entre si.

### Representação Gráfica do Diagrama

<img width="1250" height="1120" alt="der_grafico_ezgestor" src="https://github.com/user-attachments/assets/35d33eec-6214-456c-a08b-6726a0214044" />

O **Diagrama de Entidade-Relacionamento (DER)** descreve a estrutura lógica do banco de dados do sistema, estabelecendo como as informações se organizam e se relacionam entre si. Ele define as entidades centrais — como **Empresas, Usuários, Planos, Assinaturas, Produtos, Clientes, Vendas, ItensVenda** e **LançamentosFinanceiros** — e suas interdependências, garantindo a coerência e integridade dos dados ao longo de todo o ciclo de operação do software.

No centro do modelo está a entidade **Empresa**, que funciona como base para todas as demais. Cada empresa possui uma **Assinatura**, vinculada a um **Plano**, o que reflete o tipo de serviço contratado e seu estado atual (ativa, inadimplente ou cancelada). Além disso, uma empresa pode possuir diversos **Usuários**, responsáveis por operar o sistema com diferentes níveis de acesso, bem como um conjunto de **Produtos**, **Clientes** e **Vendas** que compõem suas operações comerciais.  

As relações entre as demais entidades reforçam a lógica de negócio do sistema: cada **Venda** pertence a uma empresa e pode estar associada a um **Cliente**, ainda que de forma opcional. Uma venda contém múltiplos **ItensVenda**, representando os produtos comercializados naquele pedido, e cada **Produto** pode aparecer em diversos itens de venda ao longo do tempo. Por fim, uma venda pode gerar um **LançamentoFinanceiro**, responsável por registrar as movimentações monetárias da empresa, sejam elas de entrada ou saída.  

Esse modelo garante uma visão completa e integrada das operações empresariais, permitindo rastrear desde o nível de assinatura e plano até as transações financeiras e o controle de estoque. O DER, portanto, não apenas define a estrutura técnica do banco de dados, mas traduz de forma fiel as regras de negócio e o fluxo lógico que sustentam o funcionamento do sistema.


---

## 2. Diagrama de Classes (Formato de Texto)

A seguir, a descrição das classes que compõem o sistema, seus atributos, métodos e relacionamentos.

<img width="701" height="867" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/8d39cedb-a2ad-44a4-82b3-4998b8427c04" />

# Relacionamentos em diagramas de classe

<img width="207" height="232" alt="image" src="https://github.com/user-attachments/assets/f9659e1a-7955-4677-bbfd-91df8969053b" />


O **Diagrama de Classes** representa de forma visual a estrutura do sistema orientado a objetos, exibindo suas classes, atributos, métodos e a forma como essas classes se relacionam entre si. Ele é uma das partes centrais da modelagem UML (Unified Modeling Language) e serve para traduzir a lógica do software em um formato compreensível tanto para desenvolvedores quanto para quem deseja entender a arquitetura do sistema sem precisar analisar o código diretamente. Por meio desse diagrama, é possível observar como os componentes do sistema interagem, quais entidades dependem umas das outras e de que maneira os dados e comportamentos estão organizados. Assim, o diagrama de classes funciona como um mapa estrutural do projeto, permitindo planejamento, manutenção e expansão do software de maneira mais segura e coerente.

Neste modelo, a classe **Empresa** atua como o ponto central da estrutura, sendo responsável por agrupar todos os elementos operacionais do sistema. Ela mantém relações de composição e agregação com outras classes, como **Assinatura**, **Usuário**, **Produto**, **Cliente** e **Venda**, refletindo o vínculo entre a empresa e seus recursos internos. A classe **Usuário** associa-se à empresa, representando os indivíduos que operam o sistema com diferentes níveis de acesso e permissões. A **Assinatura** conecta-se a um **Plano**, definindo o tipo de serviço contratado e suas condições de pagamento, enquanto a **Venda** estabelece relação direta com **Cliente** e **ItemVenda**, compondo o processo comercial. Já **Produto** e **ItemVenda** expressam o fluxo de mercadorias, e o **LançamentoFinanceiro** registra os movimentos monetários decorrentes dessas operações.  

Esse diagrama, portanto, não apenas organiza as classes do sistema, mas traduz as regras de negócio em estrutura lógica, permitindo entender como o software gerencia empresas, vendas, assinaturas e finanças de forma integrada. Ele fornece uma visão completa das responsabilidades de cada classe e das relações entre elas, facilitando tanto o desenvolvimento quanto a documentação técnica do projeto.
