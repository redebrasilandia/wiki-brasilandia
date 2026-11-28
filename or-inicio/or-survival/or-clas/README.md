# ⚔️ | Clãs

Crie um clã, convide amigos, defina uma base e converse em um chat só do grupo.

{% hint style="info" %}
Digite `/clan` para abrir o **menu** do sistema e `/clan ajuda` para ver a lista de comandos.
{% endhint %}

***

## 🛡️ Criar um clã

```
/clan criar <tag> <nome>
```

| Argumento | O que é                                     |
| --------- | ------------------------------------------- |
| `<tag>`   | Sigla curta que aparece ao lado do seu nome |
| `<nome>`  | Nome do clã                                 |

**Exemplo:**

```
/clan criar BR Guardioes
```

Depois de criar, o líder usa `/clan verificar` para **verificar o clã**. Alguns recursos só funcionam com o clã verificado.

***

## ✉️ Convites e entrada

| Quem             | Comando                                                            | Exemplo                |
| ---------------- | ------------------------------------------------------------------ | ---------------------- |
| Líder            | `/clan convidar <jogador>`                                         | `/clan convidar Steve` |
| Convidado        | `/accept` para aceitar                                             | —                      |
| Convidado        | `/deny` para recusar                                               | —                      |
| Qualquer jogador | `/clan alternar convidar` — liga/desliga o recebimento de convites | —                      |

***

## 🚪 Sair do clã

| Comando           | O que faz                                 |
| ----------------- | ----------------------------------------- |
| `/clan abandonar` | Sai do seu clã (pede confirmação no chat) |
| `/clan debandar`  | **Líder:** dissolve o clã                 |

{% hint style="warning" %}
O último líder não pode sair sem nomear outro líder ou dissolver o clã.
{% endhint %}

***

## 👥 Membros e liderança

| Comando                     | O que faz                      | Exemplo                 |
| --------------------------- | ------------------------------ | ----------------------- |
| `/clan expulsar <membro>`   | Líder expulsa um membro        | `/clan expulsar Alex`   |
| `/clan promover <membro>`   | Promove um membro a líder      | `/clan promover Alex`   |
| `/clan rebaixar <líder>`    | Rebaixa um líder               | `/clan rebaixar Alex`   |
| `/clan confiar <membro>`    | Marca um membro como confiável | `/clan confiar Alex`    |
| `/clan naoconfiar <membro>` | Remove a confiança             | `/clan naoconfiar Alex` |

***

## 🏠 Base do clã

| Comando                | O que faz                                      |
| ---------------------- | ---------------------------------------------- |
| `/clan base definir`   | **Líder:** define a base onde você está        |
| `/clan base`           | Teleporta para a base do clã                   |
| `/clan base limpar`    | **Líder:** remove a base                       |
| `/clan reagrupar mim`  | **Líder:** chama os membros para a sua posição |
| `/clan reagrupar base` | **Líder:** leva os membros para a base         |

***

## 💬 Comunicação

| Comando                             | O que faz                 |
| ----------------------------------- | ------------------------- |
| `/. <mensagem>`                     | Fala no chat do clã       |
| `/clan avisos`                      | Mostra o quadro de avisos |
| `/clan avisos adicionar <mensagem>` | Publica um aviso          |
| `/clan avisos limpar`               | **Líder:** limpa o quadro |

***

## 📊 Informações

| Comando              | O que mostra                  |
| -------------------- | ----------------------------- |
| `/clan listar`       | Todos os clãs                 |
| `/clan perfil`       | Perfil do seu clã             |
| `/clan membros`      | Membros do seu clã            |
| `/clan coordenadas`  | Coordenadas dos membros       |
| `/clan estatisticas` | Estatísticas dos membros      |
| `/clan ranking`      | Ranking de clãs               |
| `/clan detalhes`     | Suas informações como jogador |

***

## ⚙️ Configurações

| Comando                   | O que faz                                    |
| ------------------------- | -------------------------------------------- |
| `/clan descricao <texto>` | **Líder:** define a descrição do clã         |
| `/clan mudartag <tag>`    | **Líder:** troca a tag                       |
| `/clan renomear <nome>`   | **Líder:** troca o nome                      |
| `/clan clanff permitir`   | **Líder:** libera fogo amigo no clã          |
| `/clan clanff bloquear`   | **Líder:** bloqueia fogo amigo no clã        |
| `/clan alternar tag`      | Mostra ou esconde a tag ao lado do seu nome  |
| `/clan alternar avisos`   | Liga ou desliga o quadro de avisos ao entrar |

***

## 🤝 Alianças, rivalidades e guerra

| Comando                        | O que faz                       |
| ------------------------------ | ------------------------------- |
| `/clan aliado adicionar <tag>` | **Líder:** cria uma aliança     |
| `/clan aliado remover <tag>`   | **Líder:** desfaz a aliança     |
| `/clan rival adicionar <tag>`  | **Líder:** declara rivalidade   |
| `/clan rival remover <tag>`    | **Líder:** encerra a rivalidade |
| `/clan guerra iniciar <tag>`   | **Líder:** inicia uma guerra    |
| `/clan guerra finalizar <tag>` | **Líder:** encerra a guerra     |

**Exemplo:**

```
/clan aliado adicionar ABC
```
