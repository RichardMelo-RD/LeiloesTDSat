# LeiloesTDSat – Sistema de Leilões

## Sobre o projeto

O LeiloesTDSat é um sistema desktop para informatizar as rotinas de uma casa de leilões. A proposta é permitir o cadastro de produtos, a consulta dos itens cadastrados e o registro das vendas realizadas.

O projeto está em desenvolvimento: as telas de cadastro e de listagem já existem, e já é possível cadastrar e listar produtos no banco de dados. A venda e a consulta de vendas serão implementadas na próxima etapa.

### Funcionalidades

- [x] Cadastrar produtos com nome e valor
- [x] Listar os produtos cadastrados
- [ ] Vender um produto a partir do seu ID
- [ ] Consultar os produtos vendidos

## Tecnologias utilizadas

- Java (interface gráfica com Swing)
- MySQL
- JDBC (MySQL Connector/J)
- Apache NetBeans (Ant)
- Git e GitHub

## Como executar

1. Importe no MySQL o script `banco/uc11.sql`, que cria o banco `uc11` e a tabela `produtos`.
2. Abra o projeto no NetBeans com o JDK 17 ou superior.
3. Se necessário, ajuste o usuário e a senha do banco em `src/conectaDAO.java`.
4. Execute o projeto. A tela de cadastro (`cadastroVIEW`) será aberta.

## Autor

Richard Melo – Técnico em Desenvolvimento de Sistemas, Senac EAD
