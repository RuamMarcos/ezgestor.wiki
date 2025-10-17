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

* **Classe: Empresa**
    * **Atributos:** `id_empresa` (int), `nome_fantasia` (str), `razao_social` (str), `cnpj` (str), `data_cadastro` (datetime)
    * **Relacionamentos:**
        * `assinatura`: Assinatura (Composição, 1-para-1)
        * `usuarios`: List[Usuario] (Agregação, 1-para-N)
        * `produtos`: List[Produto] (Agregação, 1-para-N)
        * `clientes`: List[Cliente] (Agregação, 1-para-N)
        * `vendas`: List[Venda] (Agregação, 1-para-N)
    * **Métodos:** `adicionar_usuario()`, `adicionar_produto()`, `registrar_venda()`, `gerar_relatorio_financeiro()`

* **Classe: Usuario**
    * **Atributos:** `id_usuario` (int), `nome` (str), `email` (str), `_senha_hash` (str), `nivel_acesso` (str)
    * **Relacionamentos:** `empresa`: Empresa (Associação, N-para-1)
    * **Métodos:** `autenticar()`, `alterar_senha()`, `tem_permissao()`

* **Classe: Plano**
    * **Atributos:** `id_plano` (int), `nome` (str), `preco_mensal` (float)

* **Classe: Assinatura**
    * **Atributos:** `id_assinatura` (int), `data_inicio` (date), `data_proximo_pagamento` (date), `status` (str), `meses_ativos` (int)
    * **Relacionamentos:** `plano`: Plano (Associação, N-para-1)
    * **Métodos:** `renovar()`, `cancelar()`, `esta_ativa()`

* **Classe: Produto**
    * **Atributos:** `id_produto` (int), `codigo_do_produto` (str), `nome` (str), `preco_venda` (float), `preco_custo` (float), `quantidade_estoque` (int)
    * **Métodos:** `atualizar_estoque()`, `esta_com_estoque_baixo()`

* **Classe: Cliente**
    * **Atributos:** `id_cliente` (int), `nome` (str), `telefone` (str), `email` (str)

* **Classe: Venda**
    * **Atributos:** `id_venda` (int), `data_venda` (datetime), `valor_total` (float), `forma_pagamento` (str), `status` (str)
    * **Relacionamentos:**
        * `cliente`: Cliente (Associação, N-para-1, opcional)
        * `itens`: List[ItemVenda] (Composição, 1-para-N)
    * **Métodos:** `adicionar_item()`, `calcular_total()`, `finalizar_venda()`

* **Classe: ItemVenda**
    * **Atributos:** `quantidade` (int), `preco_unitario_na_venda` (float)
    * **Relacionamentos:** `produto`: Produto (Associação, 1-para-1)

* **Classe: LancamentoFinanceiro**
    * **Atributos:** `id_lancamento` (int), `descricao` (str), `valor` (float), `tipo` (str), `data_lancamento` (date), `categoria` (str)
    * **Relacionamentos:** `venda`: Venda (Associação, 1-para-1, opcional)