# Links
- [changeClothesElement](#changeClothesElement) --> 'Altera/seta/remove a roupa de um jogador`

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

## changeClothesElement
**Syntax**
```lua
exports['sqh_custom']:changeClothesElement('ped' theElement, 'element or table' forPlayer, 'table' infos)
```
**Required arguments**
-  _**theElement:**_ Elemento que você irá setar a roupa (player)
-  _**forPlayer:**_ Quem irá ver as roupas desse elemento
-  _**table:**_ Uma tabela que necessita dos seguintes índices:
    - **typeModel:** O tipo de roupa que você está mudando ('corp' ou 'default')
    - **bodyPart:**  A parte do corpo que a roupa irá ser colocada ('torso', 'legs', 'head', 'feet'...)
    - **clotheType** O tipo da roupa que será colocada, ('camisa.padrao')
    - **clotheTexture** A textura da roupa que será colocada, ('1.png')
    - **gender** O gênero do jogador, ('male' or 'female')

**Example**
```css
[SERVER-SIDE]
```
O exemplo abaixo cria um comando que permite o jogador definir uma roupa nele mesmo
```lua
addCommandHandler( 'clothe', -- Exemplo: /clothe default torso camisa.padrao 10.png male
    function(player, _, typeModel, bodyPart, clotheType, clotheTexture,gender)
        if (bodyPart and clotheType and clotheTexture and clotheName) then
            exports['sqh_custom']:changeClothesElement(player, player, {typeModel = typeModel, bodyPart = bodyPart, clotheType = clotheType, clotheTexture = clotheTexture, gender = gender})
            outputChatBox('Roupa colocada com sucesso!', player, 136, 201, 115)
        else
            outputChatBox('Não foi possível adicionar a roupa! (parâmetro incorreto)', player, 201, 73, 73)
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