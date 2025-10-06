# Desafio de Projeto: Esquema Lógico e Queries para E-commerce

Este repositório contém a implementação completa do Desafio de Projeto da DIO sobre modelagem e implementação de um banco de dados para um cenário de e-commerce. O projeto inclui o script SQL para criação do esquema (DDL), a inserção de dados de exemplo (DML) e um conjunto de consultas (queries) para extrair informações relevantes do negócio.

## Descrição do Esquema Lógico

O banco de dados foi projetado para gerenciar as operações de uma loja online, focando nas interações entre clientes, produtos, pedidos e entregas. O esquema relacional foi refinado para atender a regras de negócio específicas, como a distinção entre clientes Pessoa Física e Jurídica.

### Tabelas Principais

* **`Cliente`**: Tabela principal que armazena dados comuns a todos os clientes. Atua como uma superclasse.
* **`PessoaFisica`**: Subclasse de `Cliente`, armazena dados exclusivos de clientes PF (Nome, CPF).
* **`PessoaJuridica`**: Subclasse de `Cliente`, armazena dados exclusivos de clientes PJ (Razão Social, CNPJ).
* **`Produto`**: Catálogo de produtos da loja.
* **`FormaDePagamento`**: Armazena as múltiplas formas de pagamento que um cliente pode ter cadastradas.
* **`Pedido`**: Registra cada pedido feito, vinculando um cliente, uma forma de pagamento e uma entrega.
* **`ItensPedido`**: Tabela associativa que detalha quais produtos e em que quantidade compõem cada pedido.
* **`Entrega`**: Rastreia o status e o código de rastreio de cada pedido.

### Decisões de Design e Relacionamentos

* **Cliente PF/PJ (Especialização):** A distinção entre clientes PF e PJ foi implementada usando o padrão de **Superclasse/Subclasse**. A tabela `Cliente` contém os dados comuns, enquanto `PessoaFisica` e `PessoaJuridica` contêm os dados específicos. Isso garante que um cliente seja apenas de um tipo e evita colunas nulas na tabela principal.
* **Pagamentos Múltiplos (1:N):** Um `Cliente` pode ter várias `FormaDePagamento`. Este é um relacionamento um-para-muitos, implementado com uma chave estrangeira na tabela `FormaDePagamento` que referencia o `Cliente`.
* **Pedido e Produtos (N:M):** Um `Pedido` pode conter muitos `Produto`s, e um `Produto` pode estar em muitos `Pedido`s. Este relacionamento muitos-para-muitos foi resolvido com a tabela associativa `ItensPedido`.

## Queries SQL

O arquivo `queries.sql` contém uma série de consultas projetadas para responder a perguntas de negócio. As queries utilizam cláusulas como `SELECT`, `WHERE`, `ORDER BY`, `JOIN`, `GROUP BY` e `HAVING` para extrair dados complexos e gerar atributos derivados.

### Perguntas Respondidas pelas Queries:

1.  Listagem de produtos de uma categoria específica com ordenação de preço.
2.  Classificação descritiva dos clientes (Pessoa Física ou Jurídica).
3.  Contagem de pedidos realizados por cada cliente.
4.  Identificação de clientes que fizeram mais de um pedido e o valor total gasto.
5.  Listagem de todos os clientes, incluindo aqueles que nunca fizeram um pedido.
6.  Detalhamento completo dos produtos vendidos em cada pedido, com o nome do cliente.
7.  Verificação do status de entrega de todos os pedidos.
