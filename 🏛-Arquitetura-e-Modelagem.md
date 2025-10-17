Nesta página, apresentamos a **estrutura fundamental do sistema EzGestor**, destacando tanto o modelo de dados quanto o design de software.  
As informações a seguir foram extraídas do documento de design oficial do projeto e visam oferecer uma **visão técnica clara, organizada e acessível** da arquitetura.


## 🧩 1. Diagrama de Entidade-Relacionamento (DER)

O **Diagrama de Entidade-Relacionamento (DER)** define a base lógica do banco de dados, mostrando **como as tabelas se estruturam, seus atributos e os vínculos entre elas**.  
Ele é essencial para garantir **integridade, consistência e rastreabilidade** dos dados dentro do EzGestor.

### 📊 Representação Gráfica

<p align="center">
  <img width="1250" height="1120" alt="der_grafico_ezgestor" src="https://github.com/user-attachments/assets/35d33eec-6214-456c-a08b-6726a0214044" />
</p>

O DER descreve de forma clara a relação entre as principais entidades: **Empresas, Usuários, Planos, Assinaturas, Produtos, Clientes, Vendas, ItensVenda** e **LançamentosFinanceiros**.  
No centro desse modelo está a entidade **Empresa**, que funciona como o núcleo de todas as operações.  

Cada empresa mantém **uma única Assinatura**, associada a um **Plano**, representando o tipo de serviço contratado e seu estado (ativa, inadimplente ou cancelada). Além disso, a empresa pode possuir diversos **Usuários**, **Produtos**, **Clientes** e **Vendas**, compondo toda a estrutura operacional do negócio.  

As **relações entre as entidades** refletem a lógica comercial do sistema: uma **Venda** pode estar associada a um **Cliente** (de forma opcional), conter vários **ItensVenda**, e cada **Produto** pode aparecer em múltiplos itens de venda.  
Por fim, cada venda pode gerar um **LançamentoFinanceiro**, responsável por registrar as movimentações de entrada e saída da empresa.

💡 **Em síntese:** o DER garante uma visão completa e integrada das operações empresariais, traduzindo regras de negócio em uma estrutura sólida e escalável.

---

## 🧱 2. Diagrama de Classes

O **Diagrama de Classes** representa o design do sistema orientado a objetos, mostrando as **classes, seus atributos, métodos e relacionamentos**.  
É uma peça essencial da **UML (Unified Modeling Language)**, permitindo compreender a **arquitetura lógica do software** sem precisar analisar diretamente o código-fonte.

### 🖼️ Representação Visual

<p align="center">
  <img width="701" height="867" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/8d39cedb-a2ad-44a4-82b3-4998b8427c04" />
</p>

### 🔗 Tipos de Relacionamento

<p align="center">
  <img width="207" height="232" alt="image" src="https://github.com/user-attachments/assets/f9659e1a-7955-4677-bbfd-91df8969053b" />
</p>

Neste diagrama, a classe **Empresa** ocupa posição central, atuando como agregadora de todos os elementos do sistema.  
Ela mantém relações de **composição e agregação** com **Assinatura**, **Usuário**, **Produto**, **Cliente** e **Venda**, refletindo a hierarquia e dependência entre os módulos internos.

A classe **Usuário** associa-se à empresa, representando os operadores do sistema com diferentes níveis de acesso.  
A **Assinatura** conecta-se a um **Plano**, definindo o pacote de serviço ativo.  
A **Venda** relaciona-se a um **Cliente** e contém múltiplos **ItensVenda**, que, por sua vez, referenciam os **Produtos** envolvidos.  
Por fim, o **LançamentoFinanceiro** documenta as movimentações monetárias resultantes das vendas.

⚙️ **Em resumo:** o diagrama de classes demonstra a **organização lógica e funcional** do EzGestor, destacando como os objetos interagem e colaboram entre si. Ele é a base para entender o fluxo de dados, a modularização e as responsabilidades de cada componente dentro da aplicação.

---

<p align="right">
  <i>“Modelar bem é compreender o sistema antes de construí-lo.”</i>
</p>

_Diagramas modelados [aqui](https://app.diagrams.net/)._