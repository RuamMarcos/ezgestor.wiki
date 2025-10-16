# Arquitetura e Modelagem (Design)

Nesta página, detalhamos a estrutura fundamental do sistema EzGestor, apresentando tanto o modelo de dados quanto o design de software. As descrições a seguir foram extraídas do documento de design do projeto.

---

## 1. Diagrama de Entidade-Relacionamento (DER)

Este diagrama define a estrutura das tabelas do banco de dados, seus campos e como elas se conectam entre si.

### Entidades e Atributos

* **Empresas**
    * `id_empresa` (PK, Auto-Incremento)
    * `nome_fantasia` (Texto)
    * `razao_social` (Texto)
    * `cnpj` (Texto, Único)
    * `data_cadastro` (Data/Hora)

* **Usuarios**
    * `id_usuario` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas)
    * `nome` (Texto)
    * `email` (Texto, Único)
    * `senha_hash` (Texto)
    * `nivel_acesso` (Texto: 'administrador', 'funcionário')

* **Planos**
    * `id_plano` (PK, Auto-Incremento)
    * `nome` (Texto: 'Econômico', 'Padrão', 'Avançado')
    * `preco_mensal` (Decimal)

* **Assinaturas**
    * `id_assinatura` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas, Único)
    * `id_plano` (FK para Planos)
    * `data_inicio` (Data)
    * `data_proximo_pagamento` (Data)
    * `status` (Texto: 'ativa', 'inadimplente', 'cancelada')

* **Produtos**
    * `id_produto` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas)
    * `codigo_do_produto` (Texto)
    * `nome` (Texto)
    * `preco_venda` (Decimal)
    * `preco_custo` (Decimal, Opcional)
    * `quantidade_estoque` (Inteiro)

* **Clientes**
    * `id_cliente` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas)
    * `nome` (Texto)
    * `telefone` (Texto, Opcional)
    * `email` (Texto, Opcional)

* **Vendas**
    * `id_venda` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas)
    * `id_cliente` (FK para Clientes, Opcional)
    * `data_venda` (Data/Hora)
    * `valor_total` (Decimal)
    * `forma_pagamento` (Texto)
    * `status` (Texto: 'concluida', 'cancelada')

* **ItensVenda** (Tabela de ligação)
    * `id_item_venda` (PK, Auto-Incremento)
    * `id_venda` (FK para Vendas)
    * `id_produto` (FK para Produtos)
    * `quantidade` (Inteiro)
    * `preco_unitario_na_venda` (Decimal)

* **LancamentosFinanceiros**
    * `id_lancamento` (PK, Auto-Incremento)
    * `id_empresa` (FK para Empresas)
    * `id_venda` (FK para Vendas, Opcional)
    * `descricao` (Texto)
    * `valor` (Decimal)
    * `tipo` (Texto: 'entrada', 'saida')
    * `data_lancamento` (Data)
    * `categoria` (Texto)

### Relacionamentos (Cardinalidade)

* Uma **Empresa** possui uma **Assinatura**.
* Uma **Empresa** pode ter muitos **Usuarios**, **Produtos**, **Clientes** e **Vendas**.
* Um **Plano** pode estar em muitas **Assinaturas**.
* Uma **Venda** é feita para um **Cliente** (opcional).
* Uma **Venda** possui muitos **ItensVenda**.
* Um **Produto** pode estar em muitos **ItensVenda**.
* Uma **Venda** pode gerar um **LancamentoFinanceiro**.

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