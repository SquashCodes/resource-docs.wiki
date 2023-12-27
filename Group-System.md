# Links
- [getGroups](#getGroups) --> `Retorna todos os grupos criados`
- [getGroupInfo](#getGroupInfo) --> `Retorna todos os dados de um grupo específico`
- [addGroupBalance](#addGroupBalance) --> `Adiciona dinheiro ao cofre do grupo`
- [setGroupBalance](#setGroupBalance) --> `Define o dinheiro do cofre de um grupo específico`
- [removeGroupBalance](#removeGroupBalance) --> `Retira a quantia de dinheiro especificada do cofre do grupo`

## getGroups
**Syntax**
```lua
exports['sqh_groups']:getGroups()
```
**Returns**
- Retorna uma tabela contendo todos os grupos criados e suas respectivas informações

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá retornar os grupos criados no debugscript
```lua
addCommandHandler( 'vergrupos', -- Exemplo: /vergrupos
    function(player, _)
        if (player) then
            local grupos = exports['sqh_groups']:getGroups()
            iprint(grupos)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```

## getGroupInfo
**Syntax**
```lua
exports['sqh_groups']:getGroupInfo('number' groupID)
```

**Required arguments**
-  _**groupID:**_ O id do grupo que você deseja buscar as informações

**Returns**
- Retorna uma tabela contendo todas informações do grupo que foi passado o ID

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá retornar as informações do grupo especificado no debugscript
```lua
addCommandHandler( 'vergrupo', -- Exemplo: /vergrupo 1
    function(player, _, groupID)
        if (player) then
            local grupoInfo = exports['sqh_groups']:getGroupInfo(groupID)
            iprint(grupoInfo)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```

## addGroupBalance
**Syntax**
```lua
exports['sqh_groups']:addGroupBalance('number' groupID, 'number' value)
```
**Required arguments**
-  _**groupID:**_ O id do grupo que irá receber o dinheiro
-  _**value:**_ A quantidade de dinheiro que você deseja adicionar ao cofre do grupo

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá adicionar dinheiro ao grupo especificado no comando
```lua
addCommandHandler( 'addsaldo', -- Exemplo: /addsaldo 1 5000
    function(player, _, groupID, value)
        if (player) then
            exports['sqh_groups']:addGroupBalance(tonumber(groupID), tonumber(value))
            outputChatBox('Dinheiro adicionado corretamente', player, 201, 73, 73)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```

## setGroupBalance
**Syntax**
```lua
exports['sqh_groups']:setGroupBalance('number' groupID, 'number' value)
```
**Required arguments**
-  _**groupID:**_ O id do grupo que irá receber o dinheiro
-  _**value:**_ A quantidade de dinheiro que o grupo terá agora

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá setar o dinheiro do grupo especifico para 10000
```lua
addCommandHandler( 'setsaldo', -- Exemplo: /setsaldo 1 10000
    function(player, _, groupID, value)
        if (player) then
            exports['sqh_groups']:setGroupBalance(tonumber(groupID), tonumber(value))
            outputChatBox('Dinheiro setado corretamente', player, 201, 73, 73)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```

## removeGroupBalance
**Syntax**
```lua
exports['sqh_groups']:removeGroupBalance('number' groupID, 'number' value)
```
**Required arguments**
-  _**groupID:**_ O id do grupo que irá receber o dinheiro
-  _**value:**_ A quantidade de dinheiro que será retirado do cofre do grupo

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá retirar 2500 do cofre do grupo
```lua
addCommandHandler( 'remsaldo', -- Exemplo: /remsaldo 1 2500
    function(player, _, groupID, value)
        if (player) then
            exports['sqh_groups']:removeGroupBalance(tonumber(groupID), tonumber(value))
            outputChatBox('Dinheiro removido corretamente', player, 201, 73, 73)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```




















## dada
**Syntax**
```lua
exports['sqh_groups']:getGroups('player' theElement, 'string' typeClothes)
```
**Required arguments**
-  _**theElement:**_ O jogador que você quer retornar as roupas

**Optional arguments**
-  _**typeClothes:**_ Caso você queira retornar uma roupa especifica como de ('corp', 'default', 'tattos' ou 'faceshared')

**Returns**
- Retorna uma tabela contendo as roupas do jogador

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que irá retornar as roupas do jogador no debugscript
```lua
addCommandHandler( 'retornarroupas', -- Exemplo: /retornarroupas
    function(player, _)
        if (player) then
            local roupas = exports['sqh_custom']:getPlayerClothes(player, 'default')
            iprint(roupas)
        else
            outputChatBox('Não foi possível chamar a função! (parâmetro incorreto)', player, 201, 73, 73)
        end
    end
)
```