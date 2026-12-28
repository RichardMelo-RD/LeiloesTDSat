# LeiloesTDSat – Sistema de Leilões

## Sobre o projeto

O LeiloesTDSat é um sistema desktop para informatizar as rotinas de uma casa de leilões. A proposta é permitir o cadastro de produtos, a consulta dos itens cadastrados e o registro das vendas realizadas.

O projeto está em desenvolvimento: as telas de cadastro e de listagem já existem, e as operações com o banco de dados ainda serão implementadas nas próximas etapas.

### Funcionalidades previstas

- Cadastrar produtos com nome e valor
- Listar os produtos cadastrados
- Vender um produto a partir do seu ID
- Consultar os produtos vendidos

## Tecnologias utilizadas

- Java (interface gráfica com Swing)
- MySQL
- JDBC (MySQL Connector/J)
- Apache NetBeans (Ant)
- Git e GitHub

## Como executar

1. Crie um banco de dados chamado `uc11` no MySQL e importe o script disponibilizado com a atividade.
2. Abra o projeto no NetBeans com o JDK 17 ou superior.
3. Se necessário, ajuste o usuário e a senha do banco em `src/conectaDAO.java`.
4. Execute a classe `cadastroVIEW`.

## Autor

Richard Melo – Técnico em Desenvolvimento de Sistemas, Senac EAD
