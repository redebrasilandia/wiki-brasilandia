# 🏡 | Proteção de Terrenos

Proteja sua construção marcando dois cantos com uma **Pá de Ouro**. **Não existe bloco de proteção** para colocar no chão.

{% hint style="info" %}
Você pode ter **quantos terrenos quiser**. O que limita é a quantidade de **blocos de proteção** disponíveis — cada terreno gasta blocos conforme a área.
{% endhint %}

## 🪜 Como proteger

{% stepper %}
{% step %}
## Pegue uma Pá de Ouro
{% endstep %}

{% step %}
## Vá até um canto da área que quer proteger
{% endstep %}

{% step %}
## Clique com o botão direito no bloco do canto com a pá
{% endstep %}

{% step %}
## Vá até o canto diagonalmente oposto
{% endstep %}

{% step %}
## Clique com o botão direito no segundo canto
{% endstep %}

{% step %}
## Pronto

A área entre os dois cantos está protegida.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
📐 Escolha os cantos com cuidado para a construção inteira ficar dentro da área.
{% endhint %}

## 🧱 Blocos de proteção

Todo jogador recebe **250 blocos a cada 1 hora**. As categorias VIP recebem quantidades maiores:

| Categoria          | Blocos recebidos |
| ------------------ | ---------------: |
| Membro             |     250 por hora |
| ⭐ VIP              |            5.000 |
| 💎 VIP+            |            8.000 |
| 🏆 MVP             |           12.000 |
| 🔥 MVP+            |           20.000 |
| ✨ VIP da Temporada |           30.000 |

{% hint style="warning" %}
Esses números são blocos **recebidos**, não o tamanho máximo do terreno.
{% endhint %}

**Como conseguir mais blocos:** eles também saem em [caixas](../or-survival/or-caixas-e-recompensas/), incluindo a **caixa de votação**.

**Como ver quantos blocos você tem:**

```
/claimslist
```

## 🤝 Liberar acesso para outros jogadores

Escolha o nível de acesso e use o comando **dentro do terreno**:

| Comando                     | O que libera                                        |
| --------------------------- | --------------------------------------------------- |
| `/trust <jogador>`          | Construir e usar o terreno                          |
| `/containertrust <jogador>` | Baús, plantações, animais, cama, botões e alavancas |
| `/accesstrust <jogador>`    | Entrar, usar cama, botões e alavancas               |
| `/managetrust <jogador>`    | Gerenciar quem tem acesso                           |
| `/untrust <jogador>`        | **Remove** o acesso do jogador                      |
| `/trustlist`                | Lista quem tem acesso ao terreno                    |

**Exemplo:**

```
/trust Steve
```

{% hint style="danger" %}
**Só dê acesso para quem você confia.** A Rede Brasilândia não se responsabiliza por roubos ou danos causados por quem recebeu TRUST. Confira o nick antes de enviar o comando.
{% endhint %}

## 🛠️ Gerenciar terrenos

| Comando                 | O que faz                                                  |
| ----------------------- | ---------------------------------------------------------- |
| `/claimslist`           | Lista seus terrenos e seus blocos                          |
| `/extendclaim <blocos>` | Aumenta o terreno na direção em que você está olhando      |
| `/subdivideclaims`      | Modo para dividir o terreno em áreas menores (subdivisões) |
| `/basicclaims`          | Volta ao modo normal de proteção                           |
| `/claimexplosions`      | Liga ou desliga explosões no terreno em que você está      |
| `/trapped`              | Tira você de um terreno de outro jogador se estiver preso  |

## 🗑️ Remover um terreno

Entre no terreno que quer remover e digite:

```
/abandonclaim
```

| Comando                 | O que remove                          |
| ----------------------- | ------------------------------------- |
| `/abandonclaim`         | O terreno em que você está            |
| `/abandontoplevelclaim` | O terreno e todas as suas subdivisões |
| `/abandonallclaims`     | **Todos** os seus terrenos            |

{% hint style="danger" %}
Remover um terreno deixa a construção desprotegida.
{% endhint %}
