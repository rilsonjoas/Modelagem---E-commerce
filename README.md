# Modelagem - E-commerce

Este projeto tem como objetivo apresentar e refinar um modelo de dados para um sistema de e-commerce, considerando requisitos específicos para clientes, pagamentos e entregas.

## Objetivo do Refinamento

O modelo foi aprimorado para contemplar os seguintes pontos:

1. **Cliente PJ e PF**
   - Uma conta pode ser do tipo Pessoa Jurídica (PJ) ou Pessoa Física (PF).
   - Não é permitido que uma mesma conta possua informações de ambos os tipos simultaneamente.
   - O modelo separa os dados de PJ e PF, garantindo que cada conta seja associada a apenas um tipo.

2. **Pagamento**
   - O sistema permite o cadastro de múltiplas formas de pagamento para cada cliente.
   - Cada forma de pagamento pode ser utilizada em diferentes pedidos, facilitando a flexibilidade na escolha do método de pagamento.

3. **Entrega**
   - O modelo de entrega inclui o status da entrega (ex: pendente, em trânsito, entregue, etc.).
   - Cada entrega possui um código de rastreio único, permitindo o acompanhamento do pedido pelo cliente.

## Como os pontos foram implementados

- **Cliente PJ/PF**: Utilizei uma estrutura que diferencia os dados de PJ e PF, com validação para garantir que uma conta não tenha ambos os tipos.
- **Pagamento**: Relacionei o cliente a uma tabela de formas de pagamento, permitindo múltiplos registros por cliente.
- **Entrega**: Adicionei campos para status e código de rastreio na entidade de entrega, possibilitando o controle e acompanhamento do pedido.

## Arquivos do Projeto
- `Ecommerce.mwb`: Arquivo de modelagem do banco de dados (MySQL Workbench).
- `Modelagem.png`: Imagem ilustrativa do modelo.

## Observações
- O modelo pode ser adaptado para outros bancos de dados conforme necessidade.
- Recomenda-se validar as regras de negócio na aplicação para garantir a integridade dos dados.