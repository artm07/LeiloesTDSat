# LeiloesTDSat — Sistema de Casa de Leilões

Sistema informatizado desenvolvido em Java para automatizar as rotinas de uma casa de leilões, permitindo o cadastro e a listagem dos produtos (lotes) que serão leiloados.

## Sobre o projeto

O **LeiloesTDSat** é uma aplicação desktop que informatiza as operações de uma casa de leilões. Por meio de uma interface gráfica, o sistema permite cadastrar produtos, definir seu valor e status, e listar os itens registrados, com todos os dados persistidos em um banco de dados MySQL.

A aplicação foi construída seguindo o padrão de camadas **DTO/DAO**:

- **ProdutosDTO** — representa o produto do leilão (id, nome, valor e status);
- **ProdutosDAO** — realiza as operações de acesso ao banco de dados;
- **conectaDAO** — responsável pela conexão com o MySQL;
- **cadastroVIEW / listagemVIEW** — telas da interface gráfica (Java Swing).

O projeto está versionado no GitHub como parte das práticas de segurança e qualidade de software.

## Funcionalidades

- Cadastro de produtos (lotes) do leilão
- Listagem dos produtos cadastrados
- Controle de valor e status de cada produto
- Persistência dos dados em banco de dados MySQL

## Tecnologias utilizadas

- **Java** — linguagem de programação da aplicação
- **Java Swing** — interface gráfica desktop
- **MySQL** — sistema de gerenciamento de banco de dados
- **MySQL Connector/J** — driver de conexão Java–MySQL
- **NetBeans / Apache Ant** — IDE e ferramenta de build do projeto
- **Git / GitHub** — controle de versão do código-fonte

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/NOME-DO-REPO.git
   ```
2. Importe o banco de dados **uc11** para o seu SGBD MySQL.
3. Confira as credenciais de conexão em `src/conectaDAO.java` (por padrão: `localhost`, usuário `root`, sem senha) e ajuste se necessário.
4. Abra o projeto no NetBeans e execute a aplicação.

## Autor

Desenvolvido como parte de atividade acadêmica de versionamento de código.
