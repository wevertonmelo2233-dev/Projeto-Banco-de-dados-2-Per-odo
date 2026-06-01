# Cyber Zone – Sede Recife

Bem-vindo ao **Cyber Zone – Sede Recife**, um sistema de gestão para LAN House desenvolvido para facilitar o controle operacional do ambiente, reunindo monitoramento de computadores, gerenciamento de sessões, cadastro de clientes, controle de produtos e movimentação de caixa em uma única interface. O projeto foi pensado para oferecer uma experiência visual simples, moderna e funcional para uso no dia a dia. 

## 🚀 Funcionalidades

* **Dashboard em Tempo Real:** Exibe indicadores rápidos sobre computadores disponíveis, ocupados, em manutenção e a receita em aberto. 
* **Controle de Computadores:** Lista os computadores cadastrados com número, descrição, valor por hora e status atual. 
* **Gestão de Sessões:** Permite abrir e fechar sessões, vinculando cliente e computador com cálculo automático de valor. 
* **Cadastro de Clientes:** Realiza o cadastro de novos clientes e exibe a listagem completa dos usuários registrados. 
* **Ranking de Clientes:** Mostra os clientes com maior número de sessões e maior valor gasto. 
* **Controle de Produtos:** Exibe estoque, preços e permite registrar vendas vinculadas a sessões ativas. 
* **Caixa:** Mostra entradas, saídas, saldo e histórico de lançamentos financeiros. 

## 🎨 Interface

A interface do sistema foi construída com foco em organização visual e praticidade, utilizando componentes responsivos e ícones para facilitar a navegação entre os módulos principais do sistema. O layout possui uma barra superior com relógio em tempo real e um sistema de abas para separar as áreas de Dashboard, Computadores, Sessões, Clientes, Produtos e Caixa. 

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3, JavaScript (Vanilla) e Bootstrap 5. 
* **Ícones:** Bootstrap Icons. 
* **Back-end:** Node.js com Express. 
* **API:** Comunicação entre front-end e back-end via `fetch`. 
* **Banco de dados:** Estrutura SQL com arquivos de schema, seed, procedures e otimizações. 

## 📂 Estrutura do Projeto

* `index.html` → estrutura principal da interface. 
* `style.css` → estilização visual do sistema. 
* `app.js` → lógica do front-end, consumo da API e renderização dinâmica dos dados. 
* `server.js` → inicialização do servidor e rotas principais da aplicação. 
* `1_schema.sql` → criação das tabelas do banco. 
* `2_seed.sql` → inserção dos dados iniciais.
* `3_procedures.sql` → procedures utilizadas no sistema. 
* `otimizacao.sql` → ajustes e otimizações no banco. 

## ▶️ Como Executar

No terminal do VS Code, utilize os seguintes comandos:

* `docker compose up --build -d` → inicia a aplicação e os serviços necessários. 
* `docker compose logs -f` → exibe os logs da aplicação e do banco. 
* `docker compose ps` → mostra os containers em execução. 
* `docker compose down` → encerra a aplicação. 
* `docker compose down -v` → encerra e remove volumes, útil para recriar os dados do projeto. 

## 👥 Equipe de Desenvolvimento

Este projeto foi desenvolvido colaborativamente como parte de estudos e prática em desenvolvimento de sistemas para gerenciamento de LAN House.

* Weverton Melo
* Marcos Antonio
* Ester Matias

 