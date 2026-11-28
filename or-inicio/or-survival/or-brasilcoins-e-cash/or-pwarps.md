# 🏠 | PWarps

PWarps são **warps de jogadores**: pontos de teletransporte criados por você ou por outros jogadores. Use para divulgar sua loja, farm ou construção.

***

## 🧭 Visitar uma PWarp

| Como                      | Comando              |
| ------------------------- | -------------------- |
| Abrir a lista             | `/pw`                |
| Ir direto                 | `/go <nome>`         |
| Ir em uma PWarp com senha | `/go <nome> <senha>` |
| Procurar por nome ou dono | `/pw buscar <termo>` |
| Ver informações           | `/pw info <nome>`    |

### 🪜 Pelo menu

{% stepper %}
{% step %}
## Digite `/pw`.
{% endstep %}

{% step %}
## Use os botões para filtrar por **categoria** e mudar a **ordem**.

Você pode ordenar por mais visitadas, melhor avaliadas ou mais recentes.
{% endstep %}

{% step %}
## Selecione uma PWarp.

**Clique esquerdo** na PWarp para teleportar. **Clique direito** para ver as informações.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
🚶 Ao pedir o teleporte, **não se mova** durante a contagem — se você andar, o teleporte é cancelado. Existe um tempo de espera entre um teleporte e outro.
{% endhint %}

***

## ⭐ Avaliar

```
/pw avaliar <nome> <1-5>
```

Dê uma nota de 1 a 5. Você não pode avaliar a sua própria PWarp.

***

## 🛠️ Criar a sua PWarp

{% stepper %}
{% step %}
## Vá até o local que quer divulgar.
{% endstep %}

{% step %}
## Crie a PWarp.

```
/pw criar <nome>
```
{% endstep %}

{% step %}
## Visite-a depois.

Use:

```
/go <nome>
```
{% endstep %}
{% endstepper %}

**Exemplo:**

```
/pw criar MinhaLoja
```

{% hint style="info" %}
O nome usa de 3 a 16 letras, números ou `_`. O jogo informa seu limite de PWarps ao criar.
{% endhint %}

***

## ⚙️ Gerenciar suas PWarps

Abra o menu das suas PWarps com `/pw minhas` ou edite uma específica com `/pw gerenciar <nome>`.

| Comando                            | O que faz                                                        |
| ---------------------------------- | ---------------------------------------------------------------- |
| `/pw icone <nome>`                 | Usa o **item da sua mão** como ícone                             |
| `/pw descricao <nome> <texto>`     | Define a descrição (use `remover` no lugar do texto para apagar) |
| `/pw categoria <nome> <categoria>` | Define a categoria (use `nenhuma` para tirar)                    |
| `/pw renomear <nome> <novo>`       | Troca o nome                                                     |
| `/pw mover <nome>`                 | Move a PWarp para onde você está                                 |
| `/pw deletar <nome>`               | Apaga a PWarp (pede confirmação)                                 |

**Categorias:**

| Categoria      | Use `<categoria>` |
| -------------- | ----------------- |
| 🌱 Survival    | `survival`        |
| 🛒 Lojas       | `lojas`           |
| 🌾 Farms       | `farms`           |
| 🧱 Construções | `construcoes`     |
| 🎮 Minigames   | `minigames`       |
| 📦 Outros      | `outros`          |

***

## 🔒 Controle de acesso

| Comando                            | O que faz                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `/pw privada <nome>`               | Alterna entre **pública** e **privada** (privada fica oculta; só você e convidados entram) |
| `/pw senha <nome> <senha>`         | Define uma senha (de 3 a 32 caracteres). Use `remover` no lugar da senha para tirar        |
| `/pw convidar <nome> <jogador>`    | Convida alguém (entra mesmo com PWarp privada ou com senha)                                |
| `/pw desconvidar <nome> <jogador>` | Remove o convite                                                                           |
| `/pw ban <nome> <jogador>`         | Bane um jogador da sua PWarp                                                               |
| `/pw unban <nome> <jogador>`       | Desbane o jogador                                                                          |

**Exemplo — PWarp só para amigos:**

```
/pw privada MinhaLoja
/pw convidar MinhaLoja Steve
```
