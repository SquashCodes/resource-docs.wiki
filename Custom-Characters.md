### Links
- [newClotheChest](#newClotheChest) --> `Adiciona uma roupa ao baú do jogador`
- [takeClotheChest](#takeClotheChest) --> `Remove uma roupa do baú do jogador`
- [createChest](#createChest) --> `Cria um baú/armário de roupas para um jogador`
- [deleteChest](#deleteChest) --> `Deleta um baú/armário de roupas de um jogador`
- [changeToneElement](#changeToneElement) --> `Altera o tom de pele de um jogador`
- [loadClothesPlayer](#loadClothesPlayer) --> `Carrega todas as roupas do jogador`
- [takeClothesCorp](#takeClothesCorp) --> `Remove as fardas de corporação do jogador`
- returnGender --> `Retorna o gênero do jogador`
- loadClothePlayer --> `Carrega uma roupa específica do jogador`
- changeClothesElement --> `Altera/seta/remove a roupa de um jogador`
- haveChest --> `Verifica se o jogador tem um baú`
- isClotheChest --> `Verifica se uma roupa está no bau do jogador`
- showCreatePerson --> `Abre o painel de criação de personagem caso o player não tenha uma conta`
- unloadAllClothes --> `Tira todas as roupas do jogador`
- resetCharacter --> `Deleta o personagem de um jogador da database`
- loadClothesNearest --> `Carrega as roupas de um jogador para as pessoas próximas`

### newClotheChest
**Syntax**
```lua
exports['sqh_custom']:newClotheChest('account / data' accountPlayer, 'string' bodyPart, 'string' clotheType, 'string' or 'number' clotheTexture, 'string' clotheName)
```
**Required arguments**
- _**accountPlayer:**_ Conta do jogador (game account, elementData, external, etc)
- _**bodyPart:**_ Parte do corpo
- _**clotheType:**_ Nome da roupa nas pastas de texturas
- _**clotheTexture:**_ Textura da roupa (nome do arquivo png / jpg / sha256 na pasta da textura)
- _**clotheName:**_  Nome da roupa

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador adicionar uma roupa ao baú de algúem
```lua
addCommandHandler( 'addChest', -- Exemplo: /addChest dutra torso camisa.padrao 10.sha256 T-SHIRT Squash Codes
    function(player, _, accountPlayer, bodyPart, clotheType, clotheTexture, ...)
        local clotheName = table.concat({...}, " ")
        if (accountPlayer and bodyPart and clotheType and clotheTexture and clotheName) then
            local chest = exports['sqh_custom']:newClotheChest(accountPlayer, bodyPart, clotheType, clotheTexture, clotheName)
            if (chest) then
                outputChatBox('Roupa adicionada ao baú com sucesso!', player, 136, 201, 115)
            else
                outputChatBox('Não foi possível adicionar a roupa ao baú!', player, 201, 73, 73)
            end
        else
            outputChatBox('Não foi possível adicionar a roupa ao baú!', player, 201, 73, 73)
        end
    end
)
```

### takeClotheChest
**Syntax**
```lua
exports['sqh_custom']:takeClotheChest(accountPlayer, clotheName) -- (accountPlayer: tipo da conta que está salvando na DB, nome da roupa)
```

### createChest
**Syntax**
```lua
exports['sqh_custom']:createChest(accountPlayer, posX, posY, posZ) -- (accountPlayer: tipo da conta que está salvando na DB, posição do marker X, Y e Z)
```

### deleteChest
**Syntax**
```lua
exports['sqh_custom']:deleteChest(accountPlayer) -- (accountPlayer: tipo da conta que está salvando na DB)
```

### changeToneElement
**Syntax**
```lua
exports['sqh_custom']:changeToneElement(element, gender, toneColor) -- (elemento player, gênero (male ou female), skintone (whi, pak, chi, bla, ara, lat))
```

### loadClothesPlayer 
**Syntax**
```lua
exports['sqh_custom']:loadClothePlayer(element, bodyPart, clotheTexture) -- element é player, clotheTexture não é obrigatorio (clotheTexture só no caso se o bodypart for faceshared))
```

### takeClothesCorp 
**Syntax**
```lua
exports['sqh_custom']:takeClothesCorp(element) -- (elemento Player)
```