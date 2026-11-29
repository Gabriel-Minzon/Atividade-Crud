### Relatório - CRUD de vagas

# 1 - Como o projeto funciona

O objetivo é cadastrar vagas de estágios e gerenciar por meio de programa executado no terminal. Permite registrar novas vagas, atualizar, remover, consultar e visualizar.

- C - Create(Criar): Adiciona novos registros.
- R - Read(Ler): Consulta e exibe dados.
- U - Update(Atualizar): Atualizar informações.
- D - Delete(Deletar): Deleta registros.

Quando inicia o programa, aparece no terminal um menu com as opções 1 até 5, e a opção 0 também. Quando escolhe a opção 1, o sistema pede título, empresa e telefone.

Depois, o arquivo app.py recebe as informações e chama a função criar_vaga(), que está no arquivo crud.py.

A função prepara um comando SQL utilizando INSERT INTO para inserir as informações na tabela vaga. Depois é executada pelo SQLite, que utiliza o arquivo vagas.db como banco de dados.

Por último, o comando commit(), que confirma e salva no banco de dados.

- app.py: Responsável pela interação com o usuário. Mostra o menu, recebe os dados. E chama as funções do crud.py para realizar as operações solicitadas.

- crud.py: Responsável pelas operações e pela comunicação com o banco de dados. Nele estão as funções que cadastram, listam, buscam, atualizam e removem vagas.

- schema.sql: cria a tabela e as regras de validação.

- dados_exemplo.sql: Tem comandos INSERT para exemplo para o banco de dados.

- exercicios.sql: comandos SQL para praticar.

# 2 - Exemplo de execução

## 1. Cadastro da primeira vaga

```text
Opção: 1
Título: Segurança de informação
Empresa: Tencent
Telefone (DDD 19): 19 9999-9999
Vaga cadastrada com o id 3.
```

Foi cadastrada com id 3 por eu já ter testado e inserido dados de teste.

## 2. Cadastro da segunda vaga

```text
Opção: 1
Título: Desenvolvedor de Software
Empresa: Broadcom
Telefone (DDD 19): 19 8888-8888
Vaga cadastrada com o id 4.
```

Vaga cadastrada com id 4.

## 3. Listagem das vagas

```text
Opção: 2
[3] SEGURANÇA DE INFORMAÇÃO | Tencent | 19 9999-9999
[4] DESENVOLVEDOR DE SOFTWARE | Broadcom | 19 8888-8888
```

Apareceu as duas vagas cadastradas.

## 4. Atualização de uma vaga

```text
ID da vaga: 3
Título: Técnico de tecnologia da informação
Empresa: Tencent
Telefone (DDD 19): 19 9999-9999
```

Título da vaga de id 3 foi mudada.

## 5. Remoção de uma vaga

```text
Opção: 5
ID da vaga: 4
Vaga removida.
```

A vaga de id 4 foi removida.

# 3 - Explicação de uma função

Função escolhida: criar_vaga()

A função criar_vaga(), que está no crud.py, é responsável por cadastrar novas vagas no banco de dados.

O comando SQL utilizado é INSERT INTO vaga(título, empresa, telefone) VALUES(?, ?, ?). O INSERT INTO indica que será inserido um novo registro, vaga é a tabela que recebe os dados e título, empresa e telefone são as colunas que serão preenchidas. O VALUES indica os valores que serão inseridos.

O ? são utilizados para receber os valores separadamente do comando SQL. Isso é importante para evitar que informações digitadas pelo usuário sejam interpretadas como comandos SQL, ajudando a proteger o sistema contra SQL injection.

Os valores são enviados através do comando conexao.execute(), na mesma ordem dos marcadores. O título também passa pelo método upper(), que transforma todas as letras em maiúsculas.

Depois da execução, o commit() confirma e salva o cadastro no banco de dados. Em seguida, a função utiliza cursor.lastrowid para devolver o ID gerado para a nova vaga.

No arquivo app.py, a função cadastrar() recebe esse retorno através da variável novo_id e utiliza o número para exibir uma mensagem confirmando que a vaga foi cadastrada.

Dessa forma, a função criar_vaga() realiza a inserção dos dados, salva as informações no banco e devolve o identificador do registro para que o programa principal possa informar o resultado ao usuário

# 4 - Encontre o easter egg 🥚

Descobri que o banco de dados tem regras escondidas

Essas regras estão no schema.sql, na criação da tabela, e são escritas com CHECK e NOT NULL

A primeira regra é:

```sql 
empresa  TEXT NOT NULL CHECK (length(empresa) >= 3) 
``` 

A regra exige que o nome da empresa seja maior ou igual a 3 caracteres. Por exemplo, uma empresa chamada 'AC' não será aceita, mas 'ACb' será aceita.

A segunda regra é:

```sql 
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
``` 

A regra exige que o telefone comece com 19, que seria o DDD. Assim um telefone com DDD 17 por exemplo será recusado, mas um com DDD 19 será aceito

O NOT NULL também exige que os campos tenham algum conteúdo

Quando alguma dessas regras é violadas, o SQLite impede a gravação e gera um erro, indicando que uma restrição do banco de dados não foi respeitada.

Mensagem de erro da primeira regra:

```text
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3
``` 

Mensagem de erro da segunda regra:

```text
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
``` 

Essas regras são importantes porque assim os dados ficam protegidos mesmo que sejam inseridos por outro programa ou por outro meio, sem depender apenas das verificações feitas pela aplicação. Dessa forma, o banco de dados garante que as informações armazenadas respeitam as condições estabelecidas