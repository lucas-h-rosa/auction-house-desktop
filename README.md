# 💰 Casa de Leilões

<p align="center">
  <a href="https://github.com/lucas-h-rosa/auction-house-desktop">
    <img src="https://img.shields.io/badge/GitHub-auction--house--desktop-181717?style=for-the-badge&logo=github">
  </a>
  <a href="https://www.linkedin.com/in/lucas-hochmann-rosa">
    <img src="https://img.shields.io/badge/LinkedIn-Lucas_Hochmann_Rosa-0A66C2?style=for-the-badge&logo=linkedin">
  </a>
  <a href="#-tecnologias">
    <img src="https://img.shields.io/badge/Java-Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  </a>
  <a href="#-tecnologias">
    <img src="https://img.shields.io/badge/MySQL-JDBC-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/Licença-MIT-2ea44f?style=for-the-badge">
  </a>
</p>

<p align="center">🇧🇷 Português · <a href="README.en.md">🇺🇸 English</a></p>

> Aplicação desktop em Java para cadastrar produtos de uma casa de leilões e acompanhar as vendas, criada como atividade prática do curso Técnico em Desenvolvimento de Sistemas para exercitar versionamento com Git e GitHub.

---

## 📌 Visão Geral

A **Casa de Leilões** simula o funcionamento básico de um sistema de leilões: cadastra produtos, lista os que estão à venda, marca um produto como vendido e consulta as vendas em uma tela própria. A interface foi feita em **Java Swing** com formulários do NetBeans e os dados ficam em **MySQL**.

**Status:** em desenvolvimento.

<p align="center">
  <img src="docs/cover.webp" alt="Telas de cadastro e de lista de produtos da Casa de Leilões" width="820">
</p>

---

## ✨ Funcionalidades

- Cadastro de produtos para leilão, com mensagens de sucesso e de erro.
- Persistência no banco de dados.
- Listagem de produtos disponíveis.
- Venda de produto, com atualização do status para **Vendido**.
- Tela dedicada aos produtos vendidos.
- Navegação entre telas na mesma janela com `CardLayout`.
- Alertas customizados com `JDialog`, que escurecem a tela de fundo.
- Tabelas somente leitura.

---

## 🧭 Sumário

- [Arquitetura](#️-arquitetura)
- [Tecnologias](#-tecnologias)
- [Regras de construção do projeto](#-regras-de-construção-do-projeto)
- [Requisitos](#️-requisitos)
- [Instalação](#-instalação)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Execução](#️-execução)
- [Interface](#️-interface)
- [Regras de negócio](#-regras-de-negócio)
- [Testes locais sugeridos](#-testes-locais-sugeridos)
- [Avisos](#️-avisos)
- [Autor](#‍-autor)
- [Licença](#-licença)

---

## 🏗️ Arquitetura

```text
auction-house-desktop/
├── nbproject/                   # configurações do projeto NetBeans
├── src/
│   ├── conectaDAO.java          # conexão JDBC com o MySQL
│   ├── ProdutosDAO.java         # acesso a dados (cadastro, consulta e venda)
│   ├── ProdutosDTO.java         # objeto de transferência de dados (produto)
│   ├── cadastroVIEW.java/.form  # tela de cadastro (JFrame)
│   ├── listagemVIEW.java/.form  # tela de listagem (JPanel)
│   ├── vendasVIEW.java/.form    # tela de produtos vendidos (JPanel)
│   ├── AlertaDialog.java/.form  # modal de alerta customizado
│   └── AlertaUtil.java          # utilitário para exibir alertas
├── sql/
│   └── init.sql                 # criação do banco e dados iniciais
├── docs/
│   └── cover.webp               # capa usada na documentação e no portfólio
├── portfolio.json               # metadados lidos pelo portfólio
├── README.md / README.en.md
└── LICENSE
```

---

## 🧰 Tecnologias

- Java 18+ e Java Swing (formulários do NetBeans)
- MySQL e JDBC
- Git e GitHub

---

## 📐 Regras de construção do projeto

- **Interface e documentação em português**; commits no padrão Conventional Commits.
- Os nomes de classes e métodos (`cadastroVIEW`, `ProdutosDAO`, `venderProduto`) seguem o enunciado da atividade do curso e por isso estão em português. Em projetos novos, a lógica fica em inglês.
- O nome do banco e as credenciais não ficam no código: vêm de variáveis de ambiente (veja abaixo).
- Branches: `develop` para o dia a dia e `main` como versão estável.

---

## ⚙️ Requisitos

- JDK 18 ou superior
- MySQL instalado e em execução
- NetBeans IDE (recomendado)
- Git

---

## 🔧 Instalação

```bash
git clone https://github.com/lucas-h-rosa/auction-house-desktop
cd auction-house-desktop
```

Importe o script do banco, que cria o schema `auction_house`, a tabela `produtos` e alguns registros iniciais:

```sql
SOURCE sql/init.sql;
```

O conector JDBC do MySQL não é versionado (`*.jar` está no `.gitignore`): adicione o `mysql-connector-j` à biblioteca do projeto no NetBeans.

---

## 🔐 Variáveis de Ambiente

| Variável | Descrição | Padrão |
|---|---|---|
| `DB_HOST` | Servidor do MySQL | `localhost` |
| `DB_PORT` | Porta do MySQL | `3306` |
| `DB_NAME` | Nome do banco | `auction_house` |
| `DB_USER` | Usuário | `root` |
| `DB_PASSWORD` | Senha | vazio |

A URL JDBC usa `useSSL=false`, pensada para ambiente local.

---

## ▶️ Execução

1. Abra o NetBeans e acesse **File → Open Project**.
2. Selecione a pasta `auction-house-desktop`.
3. Execute o projeto pela IDE.

---

## 🖥️ Interface

| Tela | Objetivo |
|------|----------|
| Cadastro de Produtos | Cadastrar novos produtos para leilão |
| Lista de Produtos | Exibir os produtos disponíveis e permitir a venda |
| Produtos Vendidos | Exibir apenas os itens com status `Vendido` |
| Alerta | Exibir validações e mensagens de atenção |

---

## 📋 Regras de negócio

- Cada produto tem um identificador único.
- O produto novo nasce com status **A Venda**; a venda muda para **Vendido**.
- Produtos vendidos saem da lista de disponíveis e aparecem na tela de vendas.

---

## 🧪 Testes locais sugeridos

1. Executar `sql/init.sql` no MySQL.
2. Abrir o projeto no NetBeans e executá-lo.
3. Cadastrar um produto e confirmar a gravação no banco.
4. Vender o produto na lista e conferir que ele sai dos disponíveis.
5. Abrir **Consultar Vendas** e validar que o produto aparece como vendido.

> O projeto não tem suíte de testes automatizados.

---

## ⚠️ Avisos

Projeto de estudo: não há autenticação e a conexão com o banco é pensada para uso local.

---

## 👨‍💻 Autor

**Lucas Hochmann Rosa**

- Repositório: <https://github.com/lucas-h-rosa/auction-house-desktop>
- GitHub: <https://github.com/lucas-h-rosa>
- LinkedIn: <https://www.linkedin.com/in/lucas-hochmann-rosa>
- E-mail: <contato.lucashrosa@gmail.com>

---

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](./LICENSE).

---
