# Links
- [checkPanels](#checkPanels) --> `Retorna se o jogador está com algum painel do custom weapons aberto`
- [equipWeapon](#equipWeapon) --> `Função disponivel para que você possa equipar uma arma`
- [getWeaponInfo](#getWeaponInfo) --> `Função disponivel para obter as informações de uma arma específica`
- [transferWeapon](#transferWeapon) --> `Função disponivel para transferir arma de um jogador para outro`
- [buyPaints](#buyPaints) --> `Função disponível para você fazer a compra de uma pintura para uma arma específica`
- [dropWeapon](#dropWeapon) --> `Função disponível para você dropar uma arma específica de um jogador`
- [createNewWeapon](#createNewWeapon) --> `Função disponível para você adicionar uma nova arma para o jogador`
- [playerHasWeapon](#playerHasWeapon) --> `Função disponível para verificar se o jogador tem uma arma específica`
- [getPlayerWeapons](#getPlayerWeapons) --> `Função disponível para retornar a tabela das armas com suas informações`

## checkPanels
**Syntax**
```lua
exports['sqh_weapons']:checkPanels()
```

**Example**
```css
[CLIENT-SIDE]
```
O exemplo abaixo cria um comando que irá retornar se o jogador está com um painel do custom weapons aberto ou não
```lua
addCommandHandler( 'panelIsOpen', -- Exemplo: /panelIsOpen
    function(cmd)
        local isOpen = exports['sqh_weapons']:checkPanels()
        outputChatBox('Você '..(isOpen and '' or 'não').. ' abriu um painel do weapons', 255, 255, 255)
    end
)
```

### equipWeapon
**Syntax**
```lua
exports['sqh_weapons']:equipWeapon('ped' theElement, 'number' weaponID, 'table' acessories, 'table' paint, 'number', statsWeapon, 'number' ammo)
```
**Required arguments**
-  _**theElement:**_ O jogador que você deseja equipar a arma
-  _**weaponID:**_ O id da arma que o jogador possui que você deseja equipar
-  _**acessories:**_ Uma tabela contendo os acessórios que serão equipados junto com a arma
-  _**paint:**_ Uma tabela contendo as pinturas que serão equipadas junto com a arma
-  _**statsWeapon:**_ Um número de 1 a 1000 do status da arma
-  _**ammo:**_ A quantidade de munição que o jogador terá no pente

**OBS**
- Para você pegar as informações da arma que o jogador já possui basta usar o exports [getWeaponInfo](#checkPanels)

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador equipar uma arma com as informações da arma que ele já tem (pinturas, acessórios, etc...)
```lua
addCommandHandler( 'equipWeapon', -- Exemplo: /equipWeapon 31
    function(player, _, weaponID)
        if (player and weaponID) then  
            local weaponsInfo = exports['sqh_weapons']:getWeaponInfo(player, tonumber(weaponID))
            if (weaponsInfo) then 
                exports['sqh_weapons']:equipWeapon(player, tonumber(weaponID), weaponsInfo['accessories'], weaponsInfo['paints'], weaponsInfo['stats'], weaponsInfo['ammo']['ammoEquip'])
            end
        end
    end
)
```

### getWeaponInfo
**Syntax**
```lua
exports['sqh_weapons']:getWeaponInfo('ped' theElement, 'number' weaponID)
```
**Required arguments**
-  _**theElement:**_ O jogador que possuí a arma que você deseja obter as informações
-  _**weaponID:**_ O id da arma que o você deseja obter as informações

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador ver os acessórios equipados na arma
```lua
addCommandHandler( 'infoWeapon', -- Exemplo: /infoWeapon 31
    function(player, _, weaponID)
        if (player and weaponID) then  
            local weaponsInfo = exports['sqh_weapons']:getWeaponInfo(player, tonumber(weaponID))
            if (weaponsInfo) then 
                local text = ""
                for i, v in pairs(weaponsInfo['accessories']) do 
                    if (v == 1) then 
                        text = text..i
                    end
                end
                outputChatBox('Os acessórios da sua arma são: '..text, player, 255, 255, 255, true)
            end
        end
    end
)
```

### transferWeapon
**Syntax**
```lua
exports['sqh_weapons']:transferWeapon('string' nameElement, 'string' namePlayer, 'number' weaponID, 'number' ammo, 'string' type, 'number' price)
```
**Required arguments**
-  _**nameElement:**_ O nome do jogador que possuí a arma que você deseja enviar para o outro jogador
-  _**namePlayer:**_ O nome do player que irá receber a arma
-  _**weaponID:**_ O id da arma que irá tirar do nameElementpara mandar para o outro jogador
-  _**ammo:**_ A quantidade de munições que serão enviadas
-  _**type:**_ O tipo da transferência ('sell'/'send') (caso seja sell, ele irá vender a arma, terá que especificar o argumento price!)

**Optional arguments**
-  _**price:**_ O preço da arma, deve ser especificado somente se o *type* for *sell*

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador enviar a arma para outro jogador
```lua
addCommandHandler( 'sendWeapon', -- Exemplo: /sendWeapon JoohnWiick 31 500
    function(player, _, playerName, weaponID, price)
        if (player and weaponID) then  
            local weaponsInfo = exports['sqh_weapons']:getWeaponInfo(player, tonumber(weaponID))
            if (weaponsInfo) then 
                exports['sqh_weapons']:transferWeapon(getPlayerName(player), playerName, tonumber(weaponID), weaponsInfo['ammo']['ammoEquip'], 'sell', tonumber(price))
            end
        end
    end
)
```

### buyPaints
**Syntax**
```lua
exports['sqh_weapons']:buyPaints('ped' theElement, 'number' weaponID, 'string' paint, 'number' price)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que irá comprar a pintura
-  _**weaponID:**_ O id da arma que irá adicionar a pintura
-  _**paint:**_ O nome da pintura que será comprada
-  _**price:**_ O preço da pintura

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador comprar a pintura bloodshot
```lua
addCommandHandler( 'buyPaint', -- Exemplo: /buyPaint 31 bloodshot 500
    function(player, _, weaponID, paint, price)
        if (player and weaponID) then  
            exports['sqh_weapons']:buyPaints(player, tonumber(weaponID), paint, tonumber(price))
        end
    end
)
```

### buyAccessorie
**Syntax**
```lua
exports['sqh_weapons']:buyAccessorie('ped' theElement, 'number' weaponID, 'string' accessorieModel, 'number' price)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que irá comprar o acessório
-  _**weaponID:**_ O id da arma que irá adicionar o acessório
-  _**accessorieModel:**_ O modelo do acessório que será comprado
-  _**price:**_ O preço do acessório

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador comprar o acessório de silenciador (Suppressor)
```lua
addCommandHandler( 'buyAccessorie', -- Exemplo: /buyAccessorie 31 Suppressor 500
    function(player, _, weaponID, accessorie, price)
        if (player and weaponID) then  
            exports['sqh_weapons']:buyAccessorie(player, tonumber(weaponID), accessorie, tonumber(price))
        end
    end
)
```

### dropWeapon
**Syntax**
```lua
exports['sqh_weapons']:dropWeapon('ped' theElement, 'number' weaponID)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que irá jogar a arma fora
-  _**weaponID:**_ O id da arma que você deseja jogar fora

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador jogar sua arma fora
```lua
addCommandHandler( 'lixo', -- Exemplo: /lixo 31
    function(player, _, weaponID)
        if (player and weaponID) then  
            exports['sqh_weapons']:dropWeapon(player, tonumber(weaponID))
        end
    end
)
```

### createNewWeapon
**Syntax**
```lua
exports['sqh_weapons']:createNewWeapon('ped' theElement, 'number' weaponID)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que irá receber a arma
-  _**weaponID:**_ O id da arma que você deseja dar para o jogador

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador ganhar uma arma
```lua
addCommandHandler( 'ganhar', -- Exemplo: /ganhar 31
    function(player, _, weaponID)
        if (player and weaponID) then  
            exports['sqh_weapons']:createNewWeapon(player, tonumber(weaponID))
            outputChatBox('Você ganhou a arma com sucesso', player, 255, 255, 255)
        end
    end
)
```

### playerHasWeapon
**Syntax**
```lua
exports['sqh_weapons']:playerHasWeapon('ped' theElement, 'number' weaponID)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que irá verificar se possui a arma
-  _**weaponID:**_ O id da arma que você deseja ver se o jogador possui

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador jogar verificar se ele tem uma arma
```lua
addCommandHandler( 'verificar', -- Exemplo: /verificar 31
    function(player, _, weaponID)
        if (player and weaponID) then  
            local weapon = exports['sqh_weapons']:playerHasWeapon(player, tonumber(weaponID))
            outputChatBox('Arma do id: '.. weaponID..' '..weapon, player, 255, 255, 255)
        end
    end
)
```

### getPlayerWeapons
**Syntax**
```lua
exports['sqh_weapons']:getPlayerWeapons('ped' theElement)
```
**Required arguments**
-  _**theElement:**_ O elemento jogador que você deseja obter as armas

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador ver a tabela de suas armas
```lua
addCommandHandler( 'armas', -- Exemplo: /armas
    function(player, _)
        if (player and weaponID) then  
            local weapon = exports['sqh_weapons']:getPlayerWeapons(player)
            outputChatBox('Armas: '..weapon, player, 255, 255, 255)
        end
    end
)
```