# 🌾 | Fazenda

Colha plantações com uma **enxada especial** que evolui: ela ganha XP, sobe de rank e recebe upgrades. Tudo gira em torno de dois itens: **Fragmentos de Fazendeiro** e **Núcleos de Fazenda**.

***

## 🪜 Como começar

{% stepper %}
{% step %}
## Segure uma enxada comum

Segure uma **enxada comum** na mão.
{% endstep %}

{% step %}
## Converta a enxada

Digite:

```
/fazenda converter
```
{% endstep %}

{% step %}
## Receba sua Enxada de Fazenda

Ela vira uma **Enxada de Fazenda** e **mantém os encantamentos**.
{% endstep %}

{% step %}
## Colha plantações maduras

Colha plantações **maduras** com ela.
{% endstep %}
{% endstepper %}

Digite `/fazenda` para abrir o menu do sistema.

***

## 🧩 O que você ganha ao colher

Cada plantação madura colhida com a enxada rende **Fragmentos** e **XP**:

| Plantação       | Fragmentos | XP | Preço de venda (por item) |
| --------------- | ---------: | -: | ------------------------: |
| Trigo           |          1 |  4 |                         3 |
| Cenoura         |          1 |  4 |                         3 |
| Batata          |          1 |  4 |                         3 |
| Beterraba       |          2 |  6 |                         5 |
| Frutinhas doces |          2 |  6 |                         5 |
| Cacau           |          3 | 10 |                         7 |
| Fungo do Nether |          3 | 10 |                         8 |

* 🧩 **Fragmentos de Fazendeiro** → são a **moeda dos upgrades** da enxada. Ranks maiores multiplicam os fragmentos.
* ✨ **XP** → sobe o nível da enxada.
* 💎 **Núcleo de Fazenda** → item raro que **cai ao colher**. Serve para **evoluir de rank**.

***

## 🏅 Ranks

A enxada sobe de nível com XP. No **nível máximo, com a barra de XP cheia**, ela pode evoluir de rank **gastando Núcleos que estejam no seu inventário**.

Ao evoluir, o nível **volta para 1**, mas os **upgrades são mantidos**.

| Rank       | Nível máx. | XP inicial | Fragmentos | Núcleos para evoluir |
| ---------- | ---------: | ---------: | ---------: | -------------------: |
| Iniciante  |         10 |        300 |       x1,0 |                    3 |
| Aprendiz   |         10 |      1.500 |       x1,3 |                    8 |
| Fazendeiro |         10 |      6.000 |       x1,7 |                   20 |
| Mestre     |         10 |     20.000 |       x2,2 |                   40 |
| Lendário   |         15 |     60.000 |       x3,0 |      — (rank máximo) |

{% hint style="info" %}
💡 Quanto maior o rank, **maior a chance de cair Núcleo** ao colher.
{% endhint %}

***

## 🔧 Upgrades

Com a enxada na mão, use **Shift + botão esquerdo** para abrir os upgrades. Cada nível custa **Fragmentos**.

| Upgrade                 | Libera em    | Nível máx. | Efeito por nível                      | Custo de cada nível (fragmentos)        |
| ----------------------- | ------------ | ---------: | ------------------------------------- | --------------------------------------- |
| 🌾 Colheita Dupla       | Iniciante 1  |          5 | +6% de chance de dobrar os drops      | 50 · 150 · 400 · 900 · 2.000            |
| 🧩 Fragmentos em Dobro  | Iniciante 2  |          5 | +8% de chance de dobrar os fragmentos | 80 · 250 · 700 · 1.500 · 3.500          |
| 🌱 Replantio Automático | Iniciante 4  |          1 | Replanta a colheita sozinho           | 300                                     |
| 🧪 Experiência Agrícola | Aprendiz 1   |          5 | +10% de XP                            | 200 · 600 · 1.500 · 3.500 · 8.000       |
| 📐 Colheita em Área     | Aprendiz 1   |          3 | +1 de raio (respeita proteções)       | 500 · 2.500 · 10.000                    |
| 💰 Negociante           | Fazendeiro 1 |          5 | +5% no preço da autovenda             | 400 · 1.200 · 3.000 · 7.000 · 15.000    |
| 🍀 Sorte do Núcleo      | Fazendeiro 1 |          5 | +0,1% de chance de achar Núcleo       | 1.000 · 3.000 · 8.000 · 20.000 · 50.000 |

***

## 💰 Vender a colheita

| Comando              | O que faz                                                          |
| -------------------- | ------------------------------------------------------------------ |
| `/fazenda vender`    | Abre o mercado de farming para vender                              |
| `/fazenda autovenda` | **Liga ou desliga** a autovenda: as colheitas são vendidas na hora |

***

## 🎁 Itens raros e missão diária

Ao colher, existe uma chance de achar:

* 🥕 **Cenoura Dourada** — 0,5% por colheita
* 🍎 **Maçã Dourada Encantada** — 0,01% por colheita (o servidor anuncia no chat)

**Missão diária:** colha **200** plantações no dia e receba **R$ 500**, **1 Núcleo** e **100 Fragmentos**. Reinicia à meia-noite (horário de Brasília).

***

## 📊 Outros comandos

| Comando          | O que mostra                                      |
| ---------------- | ------------------------------------------------- |
| `/fazenda info`  | Detalhes da enxada na sua mão                     |
| `/fazenda stats` | Suas estatísticas (ou `/fazenda stats <jogador>`) |
| `/fazenda top`   | Ranking de fazendeiros                            |

***

## 🚜 Áreas de fazenda e eventos

* Em **áreas de fazenda** do servidor você só quebra plantações; elas **replantam sozinhas** e a terra fica sempre molhada.
* Há **eventos de fazenda** com ganhos multiplicados por tempo limitado — o aviso sai no chat. O trabalho Fazendeiro também tem bônus: [💼 | Trabalhos](or-trabalhos.md).
* Existe o torneio **Fazendeiro**: [🏆 | Eventos e Torneios](../or-caixas-e-recompensas/or-eventos-e-torneios.md).
