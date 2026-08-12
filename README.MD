# EXPLICAÇÃO DETALHADA COMANDOS BANCOS DE DADOS

## *SSH*
###    - SSH é um comando para acessar o terminal junto do seu username e a sua senha.
* *Por Exemplo* = ssh ronaldo.alberto@10.111.9.113
    * Após isso você deverá logar com sua senha.

# ***DDL → estrutura***

## *CREATE TABLE*
###    - Para criar uma tabela você seguir os seguintes comando
**CREATE TABLE usuarios** (
    
    id INT AUTO_INCREMENT PRIMARY KEY,
    
    nome VARCHAR(100),

    criado_por VARCHAR(100) DEFAULT (USER())
);

## *DROP TABLE — Excluir tabela*
###  - Para criar uma tabela você seguir os seguintes comando

    DROP TABLE usuarios;

# ***DML → dados***

## *INSERT — Inserir dados*
###  - Adiciona novos registros dentro de uma tabela.

    INSERT INTO usuarios (nome)
    VALUES ('Guilherme');

## *SELECT — Selecionar/consultar dados*
###  - Usado para visualizar ou consultar os dados de uma tabela. Não altera os dados.

    SELECT * FROM usuarios;

## *UPDATE — Alterar dados*
### - Modifica informações que já existem em uma tabela.

UPDATE usuarios
SET nome = 'João'
WHERE id = 1;

    INSERT INTO usuarios (nome)
    VALUES ('Guilherme');

## *DELETE — Deletar dados*
###  - Remove registros de uma tabela.

    DELETE FROM usuarios
    WHERE id = 1;