# PotroCão 🐾

Sistema desktop de gestão para pet shop, desenvolvido em C# com Windows Forms e banco de dados MySQL.

### Integrantes

Ana Sophia e Lívia Fais

---

## Tema da aplicação

O **PotroCão** é um sistema de gerenciamento para pet shops. O objetivo é centralizar e facilitar a administração das principais atividades do estabelecimento, reunindo num único ambiente o controle de clientes, pets, funcionários, produtos, categorias, serviços, estoque e agendamentos.

O sistema permite cadastrar, consultar, editar, inativar e reativar essas informações. Com o cadastro de cada cliente e dos seus pets, o pet shop mantém organizados dados como espécie, raça e tutor, o que ajuda num atendimento mais personalizado e no acompanhamento dos animais.

A aplicação também organiza os serviços oferecidos, controla a agenda de atendimentos e os funcionários responsáveis por eles. No estoque, registra cada entrada e saída de produto com motivo e responsável, guarda o histórico das movimentações e avisa quando um produto está acabando.

Com uma interface intuitiva e identidade visual própria, o PotroCão busca tornar a rotina do pet shop mais simples, reduzir processos manuais e erros, e dar mais controle sobre as operações do negócio.

---

## Funcionalidades

| Módulo | O que faz |
|---|---|
| **Painel principal** | Indicadores com dados reais do banco (clientes ativos, pets ativos, agendamentos pendentes, produtos ativos e com estoque baixo), próximos agendamentos e atalhos de acesso rápido |
| **Clientes** | Cadastro, consulta, edição, inativação e reativação |
| **Pets** | Cadastro vinculado ao tutor, consulta, edição, inativação e reativação |
| **Agendamentos** | Agenda com cliente, pet, data, horário, status e funcionário responsável; só oferece horários válidos; cancelamento e consulta dos cancelados |
| **Funcionários** | Cadastro, consulta, edição, inativação e reativação |
| **Categorias** | Cadastro sem nomes repetidos; não deixa inativar categoria com produtos ativos |
| **Produtos** | Cadastro com categoria, preço e estoque inicial; destaque para estoque baixo |
| **Controle de Estoque** | Entradas e saídas com motivo e responsável, histórico de movimentações, bloqueio de estoque negativo e filtro "Só Estoque Baixo" |
| **Serviços** | Cadastro de banho, tosa e outros serviços, com preço e duração |
| **Exportação** | Todas as listagens podem ser exportadas para Excel (.xlsx) |

**Fora do escopo desta versão:** login de usuários, vendas/caixa e acesso pela internet.

---

## Tecnologias

- **Linguagem:** C# (.NET Framework 4.8)
- **Interface:** Windows Forms
- **Banco de dados:** MySQL/MariaDB (XAMPP), banco `potrocao`
- **Bibliotecas:** MySql.Data (conexão com o banco) e ClosedXML (exportação para Excel)
- **Ambiente:** Visual Studio, Windows 10 ou 11

---

## Como executar

1. Baixe o arquivo `Potrocao.zip` e extraia numa pasta fora do OneDrive (por exemplo, `C:\Projetos`).
2. Abra o XAMPP e inicie o **MySQL**.
3. No phpMyAdmin, crie um banco chamado `potrocao`, clique nele e importe o arquivo `potrocao.sql`.
4. Abra o `PotroCao.slnx` no Visual Studio.
5. Vá em **Compilação → Recompilar Solução**. Na primeira vez, o Visual Studio baixa sozinho o MySql.Data e o ClosedXML.
6. Aperte **F5** para rodar.

---

## Requisitos do projeto

São 34 requisitos funcionais, 14 regras de negócio e 13 requisitos não funcionais.

**Atores:**
- **Atendente:** cuida do dia a dia do balcão (clientes, pets, agendamentos e consultas).
- **Gerente:** faz tudo o que o atendente faz e também gerencia equipe, produtos, categorias, estoque e serviços.
- **Banco de Dados MySQL:** ator de sistema que armazena todas as informações.

### Requisitos funcionais

| Código | Módulo | Requisito | Prioridade | Situação |
|---|---|---|---|---|
| RF01 | Clientes | Cadastrar cliente com nome e telefone obrigatórios; CPF, RG, e-mail, endereço, cidade e data de nascimento opcionais | Essencial | Implementado |
| RF02 | Clientes | Editar os dados de um cliente | Essencial | Implementado |
| RF03 | Clientes | Consultar e pesquisar clientes pelo nome | Essencial | Implementado |
| RF04 | Clientes | Inativar cliente sem excluí-lo do banco | Essencial | Implementado |
| RF05 | Clientes | Listar clientes inativos e reativá-los | Importante | Implementado |
| RF06 | Pets | Cadastrar pet com nome, espécie, raça e tutor (cliente) | Essencial | Implementado |
| RF07 | Pets | Editar os dados de um pet | Essencial | Implementado |
| RF08 | Pets | Consultar e pesquisar pets | Essencial | Implementado |
| RF09 | Pets | Inativar, listar inativos e reativar pets | Importante | Implementado |
| RF10 | Agendamentos | Cadastrar agendamento com cliente, pet, data, horário, status, observações e funcionário responsável (opcional) | Essencial | Implementado |
| RF11 | Agendamentos | Ao escolher o cliente, listar somente os pets dele | Essencial | Implementado |
| RF12 | Agendamentos | Oferecer somente horários válidos: dentro do funcionamento, de 30 em 30 minutos e no futuro | Essencial | Implementado |
| RF13 | Agendamentos | Editar agendamento (data, horário, status e demais dados) | Essencial | Implementado |
| RF14 | Agendamentos | Consultar e pesquisar agendamentos por cliente ou pet | Essencial | Implementado |
| RF15 | Agendamentos | Cancelar agendamento e consultar os cancelados | Essencial | Implementado |
| RF16 | Funcionários | Cadastrar funcionário com nome, RG, e-mail, telefone, endereço, data de nascimento e cargo | Essencial | Implementado |
| RF17 | Funcionários | Editar funcionário e pesquisar por nome ou RG | Essencial | Implementado |
| RF18 | Funcionários | Inativar, listar inativos e reativar funcionários | Importante | Implementado |
| RF19 | Categorias | Cadastrar e editar categoria de produto, sem permitir nomes repetidos | Essencial | Implementado |
| RF20 | Categorias | Consultar categorias ativas, inativas ou todas | Importante | Implementado |
| RF21 | Categorias | Inativar categoria (somente sem produtos ativos vinculados) e reativá-la | Importante | Implementado |
| RF22 | Produtos | Cadastrar e editar produto com nome, categoria ativa, preço, estoque inicial e descrição, sem nomes repetidos | Essencial | Implementado |
| RF23 | Produtos | Consultar produtos por nome ou categoria, destacando os de estoque baixo | Essencial | Implementado |
| RF24 | Produtos | Inativar e reativar produto (a reativação exige a categoria ativa) | Importante | Implementado |
| RF25 | Estoque | Registrar entrada e saída de produtos com quantidade, motivo e responsável (opcional) | Essencial | Implementado |
| RF26 | Estoque | Impedir que uma saída deixe o estoque negativo | Essencial | Implementado |
| RF27 | Estoque | Manter o histórico de cada movimentação: data e hora, tipo, quantidade, estoque antes e depois | Importante | Implementado |
| RF28 | Estoque | Listar somente os produtos com estoque baixo | Importante | Implementado |
| RF29 | Serviços | Cadastrar e editar serviço com nome, preço, duração em minutos e descrição | Essencial | Implementado |
| RF30 | Serviços | Consultar, inativar e reativar serviços | Importante | Implementado |
| RF31 | Serviços | Vincular um ou mais serviços a um agendamento, registrando o preço cobrado e o valor total | Importante | Pendente |
| RF32 | Painel | Exibir indicadores reais (clientes ativos, pets ativos, agendamentos pendentes, produtos ativos e com estoque baixo) e os próximos agendamentos | Importante | Implementado |
| RF33 | Geral | Exportar as listagens de clientes, pets, funcionários, categorias, produtos, estoque e serviços para Excel (.xlsx) | Importante | Implementado |
| RF34 | Geral | Oferecer atalhos de acesso rápido no painel principal | Desejável | Implementado |

### Regras de negócio

| Código | Regra | Requisitos relacionados |
|---|---|---|
| RN01 | Funcionamento: segunda a sexta das 08h às 18h, sábado das 08h às 14h, domingo fechado | RF10, RF12 |
| RN02 | Os horários de agendamento são oferecidos em intervalos de 30 minutos | RF12 |
| RN03 | Não é permitido agendar em data ou horário que já passou. Um agendamento Pendente ou Confirmado não pode ficar com horário passado: deve ser remarcado, concluído ou cancelado | RF10, RF12, RF13 |
| RN04 | Status possíveis do agendamento: Pendente, Confirmado, Concluído e Cancelado | RF10, RF15 |
| RN05 | O funcionário responsável pelo agendamento é opcional | RF10 |
| RN06 | Registros com relacionamentos (clientes, pets, funcionários, categorias, produtos e serviços) não são excluídos: são inativados e podem ser reativados | RF04, RF09, RF18, RF21, RF24, RF30 |
| RN07 | Cada pet pertence a um único cliente (tutor) | RF06, RF11 |
| RN08 | Uma categoria com produtos ativos não pode ser inativada | RF21 |
| RN09 | Um produto só pode ser reativado se a categoria dele estiver ativa. No cadastro, só aparecem categorias ativas | RF22, RF24 |
| RN10 | O estoque nunca pode ficar negativo | RF26 |
| RN11 | Estoque baixo = 5 unidades ou menos. Esses produtos aparecem destacados em vermelho | RF23, RF28, RF32 |
| RN12 | Depois do cadastro, a quantidade em estoque só muda por movimentação de entrada ou saída, que sempre gera histórico | RF22, RF25, RF27 |
| RN13 | Categorias, produtos e serviços não podem ter nomes repetidos | RF19, RF22, RF29 |
| RN14 | Preços de produtos e serviços devem ser maiores que zero; a duração do serviço deve ser maior que zero | RF22, RF29 |

### Requisitos não funcionais

| Código | Categoria | Requisito | Prioridade |
|---|---|---|---|
| RNF01 | Plataforma | Aplicação desktop em C# com Windows Forms e .NET Framework 4.8, para Windows 10 ou 11 | Essencial |
| RNF02 | Banco de dados | Dados armazenados em MySQL/MariaDB (servidor local XAMPP, banco `potrocao`), acessado pela biblioteca MySql.Data | Essencial |
| RNF03 | Integridade | Relacionamentos garantidos por chaves estrangeiras. A movimentação de estoque grava a quantidade e o histórico na mesma transação: ou os dois mudam, ou nenhum muda | Essencial |
| RNF04 | Segurança | Todas as consultas usam parâmetros SQL, nunca valores digitados concatenados, para evitar SQL Injection | Essencial |
| RNF05 | Usabilidade | Interface padronizada com a identidade visual do PotroCão (roxo #26085F, violeta #6320B5, magenta #ED1672, dourado #FFB900, marfim #FFFDF7), botões com cor conforme a função e campos agrupados por assunto | Importante |
| RNF06 | Usabilidade | Mensagens de sucesso, alerta, erro e confirmação claras, em português, com pedido de confirmação antes de inativar, cancelar ou movimentar o estoque | Importante |
| RNF07 | Adaptabilidade | Telas de consulta e o painel se ajustam ao tamanho da janela, e o texto fica nítido em monitores com escala de 125% ou 150% | Desejável |
| RNF08 | Desempenho | Listagens e pesquisas devem responder em até 2 segundos com até 10 mil registros por tabela (meta) | Importante |
| RNF09 | Confiabilidade | Falhas de banco ou de validação exibem uma mensagem e não fecham o sistema. O painel informa quando o banco está sem conexão | Essencial |
| RNF10 | Manutenibilidade | Cores, fontes e estilos centralizados numa única classe (`Tema.cs`) e código organizado por formulário na pasta `Formularios` | Importante |
| RNF11 | Localização | Textos em português do Brasil, datas no formato dd/mm/aaaa e valores em reais (R$) com duas casas decimais | Importante |
| RNF12 | Interoperabilidade | Exportações em formato .xlsx, gerado pela biblioteca ClosedXML, abrindo no Excel sem conversão | Importante |
| RNF13 | Rastreabilidade | Registros inativados permanecem no banco, preservando o histórico de agendamentos e de estoque | Importante |

---

## Diagrama de Caso de Uso

<img width="2752" height="1536" alt="Diagrama de Caso de Uso" src="https://github.com/user-attachments/assets/81b5a878-5561-44ed-b0ef-8004e7106eee" />

---

## Próximos passos

- **RF31:** vincular serviços ao agendamento (tabela `agendamento_servico`), com cálculo do valor total.
