Sistema de Oficina Mecânica – Modelagem Conceitual
Overview

Modelagem conceitual de um sistema de controle e gerenciamento de ordens de serviço (OS) para uma oficina mecânica.

O modelo foi construído a partir da narrativa proposta, estruturando entidades, atributos, chaves e relacionamentos com foco em organização do fluxo operacional, integridade lógica e clareza das regras de negócio.

Estrutura do Modelo
Cliente

Cliente
idCliente (PK)
Nome
CPF/CNPJ
Telefone
Endereco

Relacionamento: Cliente 1:N Veiculo

Veiculo

Veiculo
idVeiculo (PK)
Placa
Marca
Modelo
Ano
idCliente (FK → Cliente)

Relacionamento: Veiculo 1:N OrdemServico

OrdemServico

OrdemServico
idOS (PK)
NumeroOS
DataEmissao
DataPrevistaConclusao
DataConclusao
ValorTotal
Status
idVeiculo (FK → Veiculo)
idEquipe (FK → Equipe)

Relacionamentos:
Veiculo 1:N OrdemServico
Equipe 1:N OrdemServico

Equipe

Equipe
idEquipe (PK)
NomeEquipe

Relacionamento: Equipe N:N Mecanico

Mecanico

Mecanico
idMecanico (PK)
Codigo
Nome
Endereco
Especialidade

Tabela associativa: Equipe_Mecanico
idEquipe (FK → Equipe)
idMecanico (FK → Mecanico)

Servico

Servico
idServico (PK)
Descricao
ValorReferenciaMaoObra

Relacionamento: OrdemServico N:N Servico

Tabela associativa: OS_Servico
idOS (FK → OrdemServico)
idServico (FK → Servico)
Quantidade
ValorCalculado

Peca

Peca
idPeca (PK)
Nome
ValorUnitario
Fabricante

Relacionamento: OrdemServico N:N Peca

Tabela associativa: OS_Peca
idOS (FK → OrdemServico)
idPeca (FK → Peca)
Quantidade
ValorUnitarioNoMomento

Regras de Negócio Consideradas

O valor total da Ordem de Serviço é composto pela soma dos serviços executados e das peças utilizadas.

Cada Ordem de Serviço é atribuída a uma equipe responsável tanto pela avaliação quanto pela execução dos serviços.

Um cliente pode possuir múltiplos veículos, e cada veículo pode possuir múltiplas ordens de serviço ao longo do tempo.

Objetivo

Demonstrar capacidade de modelagem conceitual, definição de entidades e relacionamentos, aplicação de regras de negócio e estruturação de sistemas transacionais baseados em narrativa.
