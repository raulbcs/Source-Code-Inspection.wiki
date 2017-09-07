# Engenharia de Requisitos  
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

## Catálogo dos Atores
|Ator|Descrição|  
|---|---|
|Cliente|Usuário da máquina de vender bilhetes|

## Diagrama dos casos de uso
[Diagrama dos caso de uso](https://i.imgur.com/oXQm6ze.png)

## Especificação dos casos de uso
### CSU01 - Inserir dinheiro
|Identificador|CSU01|
|---|---|
|Nome|Inserir dinheiro|
|Atores|Cliente|
|Sumário|Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.|
|Complexidade|Médio|
|Regras de negócio|N/D|
|Pré-condições|N/D|
|Pós-condições|O valor inserido é adicionado ao saldo total disponível|
|Pontos de inclusão|N/D|
|Pontos de exclusão|N/D|

#### Fluxo principal
|Ações do ator|Ações do sistema|
|---|---|
|1. O cliente insere uma nota de papel-moeda||
||2. O sistema mostra uma mensagem informando para o cliente aguardar alguns instantes|
||3. O sistema valida a nota de papel-moeda inserida|
||4. O sistema adiciona o valor ao saldo disponível|
||5. O sistema informa que a nota de papel-moeda foi aceito|
||6. O sistema informa o saldo atual. Caso de Uso é encerrado|

#### Fluxo de exceção 1: 3a. o sistema não valida a nota de papel-moeda
|Ações do ator|Ações do sistema|
|---|---|
||1. O sistema devolve a nota de papel-moeda.|
||2. Enquanto o cliente não retirar a nota de papel-moeda, o sistema informa que a nota de papel-moeda é inválida|
|3.O cliente retira a nota de papel-moeda||
||4. Volta ao passo 6. do fluxo principal|

### CSU02 - Solicitar bilhete
|Identificador|CSU02|
|---|---|
|Nome|Solicitar bilhete|
|Atores|Cliente|
|Sumário|Um único bilhete de transporte é impresso|
|Complexidade|Médio|
|Regras de negócio|N/D|
|Pré-condições|N/D|
|Pós-condições|Um bilhete é impresso e seu valor é debitado do saldo disponível|
|Pontos de inclusão|N/D|
|Pontos de exclusão|N/D|

#### Fluxo principal
|Ações do ator|Ações do sistema|
|---|---|
|1. O cliente solicita impressão do bilhete de transporte||
||2. O sistema verifica o saldo e emite o bilhete|
||3. O sistema informa o saldo atual. Caso de uso é encerrado|

#### Fluxo de exceção 1: 2a. o saldo é insuficiente para emissão do bilhete
|Ações do ator|Ações do sistema|
|---|---|
||1. O sistema informa que o saldo é insuficiente|
||2. Volta ao passo 3 do fluxo principal|