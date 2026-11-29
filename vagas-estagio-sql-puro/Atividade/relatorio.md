## Relatório - CRUD de vagas

# 1 - Como o projeto funciona

O objetivo é cadastrar vagas de estágios e gerenciar por meio de programa executado no terminal. Permite registrar novas vagas, atualizar, remover, consultar e visualizar

- C - Create(Criar): Adiciona novos registros
- R - Read(Ler): Consulta e exibe dados
- U - Update(Atualizar): Atualizar informações
- D - Delete(Deletar): Deleta registros

Quando inicia o programa, aparece no terminal um menu com as opções 1 até 5, e a opção 0 também. Quando escolhe a opção 1, o sistema pede título, empresa e telefone

Depois, o arquivo app.py recebe as informações e chama a função criar_vaga(), que está no arquivo crud.py.

A função prepara um comando SQL utilizando INSERT INTO para inserir as informações na tabela vaga. Depois é executada pelo SQLite, que utiliza o arquivo vagas.db como banco de dados.

Por último, o comando commit(), que confirma e salva no banco de dados.

- app.py: Responsável pela interação com o usuário. Mostra o menu, recebe os dados. E chama as funções do crud.py para realizar as operações solicitadas.

- crud.py: Responsável pelas operações e pela comunicação com o banco de dados. Nele estão as funções que cadastram, listam, buscam, atualizam e removem vagas.

- schema.sql: cria a tabela e as regras de validação

- dados_exemplo.sql: Tem comandos INSERT para exemplo para o banco de dados

- exercicios.sql: comandos SQL para praticar 

## 2 - Exemplo de execução

# 1. Cadastro da primeira vaga

```text
Opção: 1
Título: Segurança de informação
Empresa: Tencent
Telefone (DDD 19): 19 9999-9999
Vaga cadastrada com o id 3.
```

Foi cadastrada com id 3 por eu já ter testado e inserido dados de teste

# 2. Cadastro da segunda vaga

```text
Opção: 1
Título: Desenvolvedor de Software
Empresa: Broadcom
Telefone (DDD 19): 19 8888-8888
Vaga cadastrada com o id 4.
```

Vaga cadastrada com id 4

# 3. Listagem das vagas

```text
Opção: 2
[3] SEGURANÇA DE INFORMAÇÃO | Tencent | 19 9999-9999
[4] DESENVOLVEDOR DE SOFTWARE | Broadcom | 19 8888-8888
```

Apareceu as duas vagas cadastradas

# 4. Atualização de uma vaga

