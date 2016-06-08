# NOTA DE LIBERAÇÃO

## INTRODUÇÃO

Este documento tem como objetivo principal fornecer informações gerais sobre o  software SIMPLEX. Tais informações explicitará todas as funcionalidades, problemas e limitações.

## 1. NOTA DE LANÇAMENTO

### Simplex:

Entradas:
* Tipo do Simplex deseja (MAXIMIZAÇÃO ou MINIMIZAÇÃO)
* Quantidade de variáveis e restrições
* Entrada de dados na tabela gerada
* Executar iterações

### 2. LIMITAÇÕES E PROBLEMAS

**Limitações:**

* Não possui Análise de sensibilidade.

**Problemas:**

* Não possui método para limpar a tabela após as iterações, é necessário fechar o projeto e abrir novamente para gerar uma nova.

### 3. COMPATIBILIDADE

Requisitos| Ferramentas
--------- | ------
Sistema Operacional| Windows

     | Tecnologias
--------- | ------
Linguagem de programação| Windows Forms - C#
IDE | Visual Studio 2015

### 5. PROCEDIMENTO E ALTERAÇÃO DE CONFIGURAÇÃO DO AMBIENTE



### 6. ATIVIDADES REALIZADAS NO PERÍODO

Cod | Título | Tarefa | Situação
--------- | -------  | -------  | -------
1 | Entradas das variáveis com tratamento de erro | O usuário coloca as varáveis e o software analisa os tipos das variáveis inseridas | Concluído
2 | Opção entre MAX e MIN| O usuário pode selecionar se ele deseja que o SIMPLEX utilize o método Maximização ou Minimização | Concluído
3 | Gerar uma GRID a partir das variáveis | Após a inserção dos dados e da seleção entre MIN - MAX, a tabela é gerada | Concluído
4 | Iterações manualmente | Tarefa | Concluído