<div align="center">

# MHP2G / FUComplete — Romuleto PPSSPP Plugins Collection

[![Game](https://img.shields.io/badge/Game-MHP2G%20%2F%20FUComplete%201.4-orange)](#)
[![Game ID](https://img.shields.io/badge/ID-ULJM--05500-blue)](#)
[![Platform](https://img.shields.io/badge/Platform-PPSSPP%20(.prx)-lightgrey)](#)
[![Author](https://img.shields.io/badge/Author-Romuleto-red)](#)

**🇧🇷 [Português (Brasil)](#-português-brasil--clique-para-expandir--recolher) &nbsp;|&nbsp; 🇺🇸 [English](#-english--click-to-expand--collapse)**

</div>

---

<details open>
<summary><h2>🇧🇷 Português (Brasil) — Clique para expandir / recolher</h2></summary>

> ⚠️
> **Compatibilidade:** Todos os plugins desta coleção foram testados **exclusivamente** na ISO de **Monster Hunter Portable 2nd G (`ULJM-05500`) com o patch FUComplete 1.4**. Eles *podem* funcionar em outras versões ou com outros patches caso a estrutura do jogo coincida, mas o funcionamento **não é garantido** fora desse ambiente (não são compatíveis diretamente com as versões americanas/europeias `ULUS10391` / `ULES01213`).

| Mod | Arquivo do Plugin | Resumo |
| :--- | :--- | :--- |
| **BossDPS** | `boss_dps.prx` | Contador de dano em tempo real por jogador, barra proporcional e HP do monstro |
| **GuildHallFriends** | `guild_hall_friends.prx` | Exibe ícones para jogadores desconhecidos/amigos/full award nos nomes dos caçadores no Guild Hall |
| **TrapRemover** | `trap_remover.prx` | Permite recolher sua própria Pitfall ou Shock Trap armada apertando `○` |
| **SharpnessIndicator** | `sharpness_indicator.prx` | Esvazia visualmente a lâmina da espada no HUD conforme a afiação do nível atual diminui |


### Como os plugins funcionam?

Estes mods são distribuídos como **plugins compilados nativos do PSP (`.prx`)** para uso direto no **PPSSPP**, sem precisar modificar nenhum arquivo da sua ISO:

1. Ao abrir o jogo, o PPSSPP lê o arquivo `plugin.ini` dentro da pasta de cada mod em `PSP/PLUGINS/`.
2. Se o jogo estiver habilitado (`ULJM05500 = true`), o emulador carrega o arquivo `.prx` junto com o jogo na memória do PSP.
3. Cada plugin atua apenas nos momentos certos (Lobby Online ou Quest) e aplica suas alterações em tempo real, restaurando o comportamento padrão automaticamente quando você sai da área ou da missão.

> 🛑
> **Não altere `ModVersion` nem `Author` no `plugin.ini`:** os plugins validam `ModVersion = 1.0` e `Author = Romuleto` ao iniciar. Se esses campos forem alterados ou removidos, os plugins são desativados automaticamente ou exibem erro na tela.

---

<details>
<summary><h3>📦 Instalação e Configuração</h3></summary>

#### 1. Ative o suporte a plugins no PPSSPP
1. Abra o **PPSSPP**.
2. Acesse **Configurações → Sistema (ou Ferramentas)** e confirme que a opção de **Plugins do PSP** está **ativada** (já vem ligada por padrão nas versões mais recentes).

#### 2. Copie os plugins para a pasta do Memory Stick
Abra a pasta `memstick/PSP/PLUGINS/` do seu PPSSPP (no Windows geralmente fica em `Documentos/PPSSPP/PSP/PLUGINS/` ou dentro da pasta `memstick` do emulador).

Coloque a pasta de cada mod com seu `.prx` e `plugin.ini` dentro dela:

```text
memstick/
└── PSP/
    └── PLUGINS/
        ├── BossDPS/
        │   ├── boss_dps.prx
        │   └── plugin.ini
        ├── GuildHallFriends/
        │   ├── guild_hall_friends.prx
        │   └── plugin.ini
        ├── SharpnessIndicator/
        │   ├── sharpness_indicator.prx
        │   └── plugin.ini
        └── TrapRemover/
            ├── trap_remover.prx
            └── plugin.ini
```

#### 3. Como ativar ou desativar um mod
Abra o `plugin.ini` dentro da pasta do mod desejado e altere a linha abaixo da seção `[games]`:

```ini
[games]
ULJM05500 = true    # true = ativado | false = desativado
```

> ⚠️
> **Evite carregar Save States antigos!** Sempre que instalar, atualizar ou ativar/desativar um plugin, **inicie o jogo pelo boot normal (sem usar um Save State criado antes da alteração)**. Save States restauram a memória antiga congelada e podem impedir o funcionamento correto dos plugins ou causar travamentos.

</details>

---

### 📋 Detalhes dos Mods

---

<details>
<summary><h4>1. BossDPS (Contador de Dano) — Explicação Completa e Funcionamento Técnico</h4></summary>

Adiciona uma pequena janela no estilo da interface original do MHP2G durante as caçadas exibindo o nome do monstro grande, HP atual/máximo e o dano causado por cada jogador (valor total, barra proporcional e porcentagem sobre a vida máxima do monstro).

<details>
<summary>🖼️ Imagem & 🎬 Vídeo de Demonstração (Clique para abrir)</summary>

![BossDPS Preview](/images/ULJM05500_00002.png)

> 🎬 **Vídeo:** [Assistir demonstração do BossDPS](https://www.youtube.com/watch?v=dpNDGsuwyFc)

<a href="https://www.youtube.com/watch?v=dpNDGsuwyFc">
  <img src="https://img.youtube.com/vi/dpNDGsuwyFc/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>

</details>

#### ⚙️ Opções do `plugin.ini` (`PSP/PLUGINS/BossDPS/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = boss_dps.prx
BossHpDisplay = true
See_Other_Players_Damage = true
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

| Opção | Valores | O que faz |
| :--- | :--- | :--- |
| `BossHpDisplay` | `true` / `false` | Mostra ou oculta a linha `HP: atual/máx` abaixo do nome do monstro. Quando o boss é derrotado, exibe `SLAIN (Xs)` em contagem regressiva de 7 segundos antes de limpar da tela. |
| `See_Other_Players_Damage` | `true` / `false` | Com `true`, exibe todos os jogadores da quest (P1–P4) e **só aparece em quests multiplayer (2+ jogadores)**. Com `false`, mostra **apenas o seu próprio dano**, funcionando tanto **solo/offline** quanto em multiplayer. |
| `ULJM05500` | `true` / `false` | Liga ou desliga o plugin no PPSSPP. |

#### 🎮 Controles na Quest
- **`SELECT`**: Alterna entre os monstros grandes ativos na quest (mostrando `1/2`, `2/2`, etc. no topo da janela).
- Após matar um monstro, o placar dele permanece visível por **7 segundos** (`SLAIN`) e depois desaparece automaticamente.

---

#### 🧠 Como o BossDPS Funciona no Multiplayer (Explicação Técnica)

O **Monster Hunter Portable 2nd G** nunca envia pela rede um pacote dizendo *"Jogador X causou 140 de dano"*. Por isso, o plugin precisa trabalhar de forma diferente dependendo de quem está atuando como **Host** ou **Guest** naquele momento.

##### 1. O que é Host e Guest no MHP2G (Sistema por Área)
Ao contrário do que muitos pensam, no MHP2G **o Host do combate NÃO é necessariamente quem postou ou aceitou a quest no quadro**. O jogo funciona com **Host por área do mapa**:
- **Quem entra primeiro em uma área do mapa** se torna automaticamente o **Host daquela área** (e dos monstros que estiverem nela).
- Todos os outros caçadores que entram nessa área depois, enquanto já houver alguém lá dentro, atuam como **Guests** naquela área.
- **Troca dinâmica de Host/Guest:** se o Host atual **sair da área** (trocar de mapa, usar Farcaster ou morrer e voltar ao acampamento) e outros jogadores ficarem lá dentro, **o jogo transfere automaticamente a função de Host para um dos jogadores que permaneceu na área**. Por exemplo: se você entrou por último como Guest, todo mundo saiu da área e ficou apenas você no mapa, **você passa a ser o Host naquele instante**. Da mesma forma, se todos saírem e voltarem depois, quem entrar primeiro vira o Host novamente.

O `BossDPS` detecta essa mudança de papel em tempo real a cada golpe e atualização de HP.

##### 2. Como o HOST Contabiliza o Dano
Enquanto você é o **Host da área**, o seu jogo é o responsável por rodar o cálculo oficial de dano para **todos os jogadores** que estão batendo no monstro dentro daquela área:
1. Sempre que qualquer caçador acerta um golpe, o plugin registra esse acerto em uma **fila rápida de hits do Host** guardando quem bateu, qual monstro foi atingido, o dano exato calculado pelo jogo e o horário do golpe.
2. No instante em que o HP do monstro é reduzido, o plugin cruza a perda real de vida (limitada ao HP restante do monstro para não contar dano excedente em golpes finais) com as entradas pendentes na fila, creditando o **valor exato** para cada jogador — mesmo se dois ou três caçadores acertarem no mesmo frame.

##### 3. Como o GUEST Contabiliza o Dano (Divisão em 2 Modos + Fila de Hits)
Quando você está como **Guest** em uma área, o seu PSP **não executa** a fórmula final de dano dos golpes dos outros jogadores. Ele recebe apenas as animações/impactos visuais dos colegas pela rede e as atualizações periódicas de **HP restante** enviadas pelo Host da área.

Por causa disso, toda vez que a tela do Guest percebe que o HP do boss caiu, o algoritmo se divide em **dois modos distintos**:

- **Modo 1 — Quests com 2 Jogadores (Dedução Direta):**
  - Os seus próprios golpes são calculados localmente com precisão e guardados em uma fila temporária de sincronização (janela de 2,5 segundos para compensar o atraso da rede).
  - Quando chega a queda de HP vinda do Host, o plugin confere quanto desse dano corresponde aos seus golpes recentes na fila.
  - Se o HP caiu muito mais do que o dano que você acabou de causar, **toda a diferença restante vem obrigatoriamente do seu parceiro** e é creditada diretamente a ele.
  - Mesmo se o impacto visual do outro jogador tiver falhado naquele instante, havendo apenas 2 jogadores ativos na área, o plugin ainda consegue deduzir o dano do parceiro por exclusão.

- **Modo 2 — Quests com 3 ou 4 Jogadores (Fila de Hits de Rede + Peso Proporcional):**
  - Com 3 ou 4 caçadores na missão, já não é possível saber por exclusão quem bateu quando falta informação.
  - Nesse modo, o plugin mantém uma **fila de hits de rede** observando os ataques e colisões de **todos os jogadores presentes na área**. Para cada golpe registrado na fila, é calculado um **peso estimado de dano** levando em conta tipo de arma, ataque, afiação, elemento e a resistência da parte exata do monstro atingida.
  - Quando a atualização de HP do Host chega:
    - Se houver **apenas 1 jogador** com golpes na fila para aquele boss, **100% da queda de HP** vai para ele.
    - Se **vários jogadores** bateram antes do pacote de HP chegar, o plugin separa quedas pequenas (tiros rápidos / micro-hits) de golpes pesados e **divide o dano proporcionalmente** de acordo com o peso acumulado de cada jogador na fila.
    - Se a fila estiver vazia por algum atraso pontual, o sistema recorre ao último atacante confirmado daquele monstro dentro da janela de tempo.

##### 4. Guest Fora da Área do Boss (Com 3 ou mais Jogadores)
No MHP2G, o jogo do Guest **só processa golpes e colisões dos jogadores que estão na mesma área do mapa que ele**:
- Se você estiver em outra área (voltando do acampamento, afiando em outra zona ou enfrentando outro monstro em uma missão dupla) enquanto **2 ou 3 colegas** batem no boss em outra área:
  - O Host daquela área continua enviando o novo HP do monstro pela rede, então **a barra de vida do boss vai cair na sua tela**.
  - Porém, o seu console **não recebe eventos de colisão dos ataques que aconteceram fora da sua área**, deixando a fila de hits vazia.
  - Com 3 ou mais jogadores na quest, o Guest **não tem como saber qual dos colegas na outra zona causou aquele dano** — por isso, esse dano **não é atribuído a ninguém** no seu contador (o HP do monstro cai, mas a soma dos danos individuais na sua tela fica menor do que o HP perdido).

##### 5. Problemas de Internet e Cenários de Imprecisão
Em partidas online via Ad-Hoc (PPSSPP / HunsterVerse / ZeroTier / Radmin VPN), alguns fatores naturais da rede e do próprio jogo podem reduzir a precisão da contagem (principalmente na visão de quem está como **Guest**):

1. **Lag, Oscilação ou Perda de Pacotes na Rede:**
   - Se a conexão oscilar, vários golpes de jogadores diferentes acabam se acumulando em uma única atualização grande de HP vinda do Host, obrigando o Guest a dividir aquele bloco por peso estimado em vez de contar golpe a golpe.
   - Se um pacote de HP atrasar mais do que o tempo máximo da fila (2,5s no sync local / 10s na fila do Guest), os golpes armazenados expiram antes da queda de HP chegar.
   - Se o pacote visual do ataque de outro jogador se perder no caminho, o HP cai sem nenhum registro correspondente na fila do Guest.
2. **Guest em Área Diferente da Luta:**
   - Como explicado acima, ataques feitos em outra zona do mapa não geram eventos de colisão no Guest (afetando a atribuição quando há 3–4 jogadores).
3. **Dano de Veneno (Poison) e Efeitos Passivos:**
   - Ticks de veneno reduzem o HP do monstro periodicamente sem existir um evento de golpe naquele instante — o HP do boss diminui normalmente, mas esse dano não é somado a nenhum jogador.
4. **Pequenos Monstros, Ambiente e Dano Entre Monstros:**
   - Ataques de Bullfango, Vespoid, lava ou outro monstro grande atingindo o boss geram pequenas perdas de HP que o plugin detecta e ignora propositalmente para não atribuir dano de monstro aos caçadores.
5. **Bombas, Explosões Indiretas e Críticos Simultâneos (Guest 3–4 Jogadores):**
   - Certas explosões ou bombas cujo vínculo direto com o jogador não aparece no evento de impacto podem ficar sem atribuição.
   - Em sequências simultâneas de 3–4 jogadores na tela do Guest, acertos críticos (Affinity +25% / -25%) e pequenas variações de hitzone podem gerar leves diferenças de arredondamento em relação à contagem exata do Host.

</details>

---

<details>
<summary><h4>2. GuildHallFriends (Ícones no Guild Hall)</h4></summary>

Adiciona ícones visuais ao lado do nome dos caçadores no **Guild Hall / Lobby Online** (tanto na lista de jogadores no canto da tela quanto no nome em cima da cabeça de cada personagem), facilitando saber na hora quem já está na sua lista de Guild Cards e quem já completou todas as Awards.

<details>
<summary>🖼️ Imagem & 🎬 Vídeo de Demonstração (Clique para abrir)</summary>

![GuildHallFriends Preview](/images/guild_hall_friends.png)

> 🎬 **Vídeo:** [Assistir demonstração do GuildHallFriends](https://www.youtube.com/watch?v=89r318jUYh0)

<a href="https://www.youtube.com/watch?v=dpNDGsuwyFc">
  <img src="https://img.youtube.com/vi/89r318jUYh0/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>

</details>

#### Como funciona
- Fica ativo **apenas no Lobby / Guild Hall Online** (desativa automaticamente no modo offline e durante as quests).
- Compara o nome e o identificador único do jogador (evitando confusão entre caçadores com o mesmo nome) com sua lista salva de até **96 Guild Cards**:
  - 🐱 **Ícone Felyne**: o jogador já está salvo na sua lista de Guild Cards.
  - ❓ **Ícone de Desconhecido**: você ainda não tem a Guild Card desse jogador.
  - 🏆 **Ícone de Platina (48 Awards)**: exibido ao lado do seu nome ou de qualquer amigo de Guild Card que já tenha completado todas as **48 Awards**.

#### ⚙️ Opções do `plugin.ini` (`PSP/PLUGINS/GuildHallFriends/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = guild_hall_friends.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- Não há configurações extras além de `ULJM05500 = true/false` para ativar ou desativar o mod.

</details>

---

<details>
<summary><h4>3. TrapRemover (Recolher Armadilhas)</h4></summary>

Permite **recolher sua própria armadilha armada** durante uma missão pressionando **Bolinha (`○`)** perto dela — ideal para não desperdiçar armadilhas quando o monstro muda de área logo após você montar a trap.

<details>
<summary>🎬 Vídeo de Demonstração (Clique para abrir)</summary>

> 🎬 **Vídeo:** [Assistir demonstração do TrapRemover](https://www.youtube.com/watch?v=vrly-rxCqsU)

<a href="https://www.youtube.com/watch?v=vrly-rxCqsU">
  <img src="https://img.youtube.com/vi/vrly-rxCqsU/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>

</details>

#### Como funciona e Regras de Segurança
- Suporta **Pitfall Trap** e **Shock Trap**.
- Chegue perto da sua trap armada e aperte **`○` (Bolinha)** com a **arma embainhada** (funciona parado, andando ou correndo).
- O personagem executa a animação de agachar, remove a trap de forma sincronizada no **Multiplayer** (tanto para Host quanto para Guest) e devolve **1x Trap** para a sua bolsa.
- **Proteções e anti-exploit:**
  - Só permite recolher **a sua própria armadilha** (no multiplayer ninguém consegue pegar a trap de outro jogador).
  - **Não ativa com a arma sacada**.
  - **Bloqueado** se você já estiver carregando outra trap igual na bolsa ou se os 24 espaços da bolsa estiverem cheios.
  - Se a animação for **interrompida** (por exemplo, ao levar um golpe do monstro) antes de terminar, o recolhimento é cancelado com segurança sem destruir a trap nem duplicar o item.

#### ⚙️ Opções do `plugin.ini` (`PSP/PLUGINS/TrapRemover/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = trap_remover.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- Não há configurações extras além de `ULJM05500 = true/false` para ativar ou desativar o mod.

</details>

---

<details>
<summary><h4>4. SharpnessIndicator (Indicador Visual de Afiação)</h4></summary>

Transforma o ícone original da espada no HUD em um indicador progressivo em tempo real, mostrando exatamente quanto falta para a sua afiação atual cair para o próximo nível — preservando o efeito de brilho pulsante original do jogo.

<details>
<summary>🖼️ Imagem & 🎬 Vídeo de Demonstração (Clique para abrir)</summary>

![SharpnessIndicator Preview](/images/sharpness_indicator_preview.png)

> 🎬 **Vídeo:** [Assistir demonstração do SharpnessIndicator](https://www.youtube.com/watch?v=k0K0NtrS6yk)

<a href="https://www.youtube.com/watch?v=k0K0NtrS6yk">
  <img src="https://img.youtube.com/vi/k0K0NtrS6yk/hqdefault.jpg" alt="Assistir demonstração do SharpnessIndicator" width="600" />
</a>

</details>


#### Como funciona
- Fica ativo **apenas dentro das quests** e **somente com armas corpo a corpo (Blademaster)** equipadas (armas de Gunner como Light Bowgun, Heavy Bowgun e Bow não possuem afiação e não sofrem alterações).
- Esvazia a cor e o brilho pulsante da lâmina **da direita para a esquerda** (da ponta em direção à guarda) proporcionalmente à afiação restante dentro da cor atual, deixando o trecho já gasto **escuro/apagado** enquanto o cabo e a guarda permanecem intactos.
- Conta com transição suave sub-pixel na ponta ativa da lâmina, garantindo retorno visual claro a cada golpe mesmo em barras de afiação muito longas.
- Respeita automaticamente a tabela exata de cada arma, os efeitos de skills como **Sharpness +1** e **Razor Sharp / Sharp Sword**, o máximo natural da arma (mesmo quando termina no meio de uma cor) e o limite máximo **Roxo** do jogo.
- Ao afiar com **Whetstone** (Pedra de Afiar), a lâmina preenche novamente na hora.
- Funciona 100% localmente no HUD do jogador, sem qualquer impacto no multiplayer.

#### ⚙️ Opções do `plugin.ini` (`PSP/PLUGINS/SharpnessIndicator/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = sharpness_indicator.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- Não há configurações extras além de `ULJM05500 = true/false` para ativar ou desativar o mod.

</details>

</details>

---

<details>
<summary><h2>🇺🇸 English — Click to expand / collapse</h2></summary>

> ⚠️
> **Compatibility:** All plugins in this pack were developed and tested **exclusively** on the **Monster Hunter Portable 2nd G (`ULJM-05500`) ISO patched with FUComplete 1.4**. They *may* work on other versions or patches if game data aligns, but compatibility is **not guaranteed** outside that setup (they do not work directly on US/EU MHFU releases `ULUS10391` / `ULES01213`).

| Mod | Plugin File | Summary |
| :--- | :--- | :--- |
| **BossDPS** | `boss_dps.prx` | Real-time per-player damage counter, proportional bar, and large monster HP overlay |
| **GuildHallFriends** | `guild_hall_friends.prx` | Displays icons for unknow/friend/full award next to hunter names in the Gathering Hall |
| **TrapRemover** | `trap_remover.prx` | Lets you pick up your own armed Pitfall or Shock Trap by pressing `○` |
| **SharpnessIndicator** | `sharpness_indicator.prx` | Progressively drains the HUD sword blade from right to left as your current sharpness depletes |

### How do these plugins work?

These mods are distributed as **pre-compiled native PSP plugins (`.prx`)** for **PPSSPP**, without permanently modifying any files inside your game ISO:

1. When you launch the game, PPSSPP reads the `plugin.ini` file inside each mod folder under `PSP/PLUGINS/`.
2. If the game ID (`ULJM05500 = true`) is enabled, PPSSPP loads the `.prx` directly into PSP memory alongside the game.
3. Each plugin automatically detects whether you are in the Online Gathering Hall or in a Quest, applies its features in real time, and cleanly restores normal game behavior whenever you leave.

> 🛑
> **Do not change `ModVersion` or `Author` in `plugin.ini`:** every plugin verifies `ModVersion = 1.0` and `Author = Romuleto` on startup. Modifying or removing those lines disables the plugins or triggers an error notice on screen.

---

<details>
<summary><h3>📦 Installation & Configuration</h3></summary>

#### 1. Enable PSP plugins in PPSSPP
1. Open **PPSSPP**.
2. Go to **Settings → System (or Tools)** and make sure **PSP Plugins** support is **enabled** (enabled by default in recent PPSSPP versions).

#### 2. Copy the plugin folders to your Memory Stick
Open your PPSSPP `memstick/PSP/PLUGINS/` directory (on Windows, usually `Documents/PPSSPP/PSP/PLUGINS/` or inside PPSSPP's `memstick` folder).

Place each mod's folder containing its `.prx` and `plugin.ini` inside:

```text
memstick/
└── PSP/
    └── PLUGINS/
        ├── BossDPS/
        │   ├── boss_dps.prx
        │   └── plugin.ini
        ├── GuildHallFriends/
        │   ├── guild_hall_friends.prx
        │   └── plugin.ini
        ├── SharpnessIndicator/
        │   ├── sharpness_indicator.prx
        │   └── plugin.ini
        └── TrapRemover/
            ├── trap_remover.prx
            └── plugin.ini
```

#### 3. Enabling or disabling individual mods
Open the `plugin.ini` file inside the mod's folder and toggle the line under `[games]`:

```ini
[games]
ULJM05500 = true    # true = enabled | false = disabled
```

> ⚠️
> **Avoid old Save States!** Whenever you install, update, or toggle a plugin, **boot the game normally instead of loading a Save State made before the change**. Save States freeze prior memory state and can cause broken behavior or crashes when plugin states change.

</details>

---

### 📋 Mod Breakdown

---

<details>
<summary><h4>1. BossDPS (Boss Damage Counter) — Full Technical Breakdown</h4></summary>

Adds a compact native-style MHP2G HUD overlay during hunts displaying the large monster's name, current/max HP, and each hunter's damage dealt (exact total, proportional colored bar, and percentage of the monster's maximum HP).

<details>
<summary>🖼️ Preview Image & 🎬 Demo Video (Click to open)</summary>

![BossDPS Preview](/images/ULJM05500_00002.png)

 > 🎬 **Vídeo:** [Watch BossDPS Showcase](https://www.youtube.com/watch?v=dpNDGsuwyFc)

<a href="https://www.youtube.com/watch?v=dpNDGsuwyFc">
  <img src="https://img.youtube.com/vi/dpNDGsuwyFc/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>

</details>

#### ⚙️ `plugin.ini` Options (`PSP/PLUGINS/BossDPS/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = boss_dps.prx
BossHpDisplay = true
See_Other_Players_Damage = true
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

| Option | Values | Description |
| :--- | :--- | :--- |
| `BossHpDisplay` | `true` / `false` | Shows or hides the `HP: current/max` line under the monster's name. When slain, displays a 7-second `SLAIN (Xs)` countdown before clearing from the HUD. |
| `See_Other_Players_Damage` | `true` / `false` | When `true`, shows all party members (P1–P4) and **only renders during multiplayer quests (2+ players)**. When `false`, displays **only your own damage**, working in **both solo/offline and multiplayer** quests. |
| `ULJM05500` | `true` / `false` | Enables or disables the plugin in PPSSPP. |

#### 🎮 In-Quest Controls
- **`SELECT`**: Cycles through active large monsters in the quest (showing `1/2`, `2/2`, etc. in the header).
- Defeated monsters stay visible for **7 seconds** (`SLAIN`) before hiding automatically.

---

#### 🧠 How BossDPS Works in Multiplayer (Technical Overview)

**Monster Hunter Portable 2nd G** never broadcasts a network packet saying *"Player X dealt 140 damage."* Because of that, the plugin handles damage tracking completely differently depending on whether your console is acting as **Host** or **Guest** at any given moment.

##### 1. How Host & Guest Actually Work in MHP2G (Per-Area System)
Contrary to a common misconception, **combat Host is NOT fixed to whoever posted or accepted the quest**. Instead, MHP2G assigns **Host authority per map area**:
- **Whoever enters a map zone first** becomes the **Area Host** for that zone (and any monsters inside it).
- Every other hunter who enters that zone afterward while someone is already inside acts as a **Guest** for that area.
- **Dynamic Host/Guest switching:** if the current Area Host **leaves the zone** (moves to another map area, uses a Farcaster, or carts back to camp) while other players remain inside, **the game automatically transfers Area Host authority to one of the remaining hunters**. For example, if you arrived last as a Guest, everyone else leaves, and only you remain in that zone, **you immediately become the Area Host**. Likewise, if everyone leaves an area and returns later, whoever walks in first becomes the Host again.

`BossDPS` adapts to this role change dynamically on every hit and HP update.

##### 2. How the HOST Counts Damage
While you are the **Area Host** of a zone, your console runs the authoritative damage calculation for **every hunter** attacking the monster in that zone:
1. Whenever any player lands an attack, the plugin pushes that event into a **fast Host hit queue** containing who attacked, which monster was hit, the exact damage computed by the game, and a timestamp.
2. As soon as the monster's HP drops, the plugin matches the actual HP lost (capped at the monster's remaining HP so overkill on the killing blow never inflates totals) against pending queue entries, crediting the **exact damage** to each player — even when multiple hunters strike on the exact same frame.

##### 3. How a GUEST Counts Damage (Two Modes + Hit Queue System)
When you are a **Guest** in an area, your PSP **does not run** the authoritative damage calculation for teammates' hits. Your console only receives their synced attack animations/impacts and periodic **remaining HP updates** sent by the Area Host.

Whenever a Guest detects that the monster's HP dropped, attribution splits into **two distinct modes**:

- **Mode 1 — 2-Player Quests (Direct Deduction):**
  - Your own hits are calculated accurately on your console and kept in a short sync queue (2.5-second window to account for network latency).
  - When an HP drop arrives from the Area Host, the plugin matches your recent queued hits against that HP loss.
  - If the monster's HP dropped significantly more than what you dealt, **the entire remaining difference must belong to your partner** and is credited directly to them.
  - Even if your partner's visual impact missed a frame over the network, with only 2 active players in the zone the plugin can still attribute the remaining HP drop to your partner by elimination.

- **Mode 2 — 3 or 4-Player Quests (Network Hit Queue + Proportional Weighting):**
  - With 3 or 4 hunters, deduction by elimination is no longer possible when multiple teammates are attacking.
  - In this mode, the plugin maintains a **network hit queue** tracking attack impacts and collisions from **every hunter inside the area**. Each queued hit receives an **estimated damage weight** calculated from weapon class, attack power, sharpness, element, and the exact monster body part hit.
  - When the Area Host's HP sync arrives:
    - If **only 1 hunter** is in the hit queue for that monster, **100% of the HP drop** goes to that hunter.
    - If **multiple hunters** hit the monster before the HP packet arrived, the plugin separates small rapid chips/shots from heavy hits and **splits the HP drop proportionally** according to each player's queued hit weights.
    - If the queue happens to be empty due to temporary sync delay, it falls back to the last confirmed attacker on that monster within the queue window.

##### 4. Guest Outside the Monster's Area (With 3+ Players)
In MHP2G, a Guest console **only simulates attack hitboxes and collisions for players in the same map area as you**:
- If you are in a **different zone** (carted to camp, sharpening elsewhere, or fighting a second monster in a multi-monster quest) while **2 or 3 teammates** attack the boss in another area:
  - The Area Host still broadcasts the boss's updated HP over the network, so **the boss HP bar still goes down on your screen**.
  - However, your console **never receives collision events for attacks happening outside your current zone**, leaving your hit queue empty.
  - With 3 or more hunters in the quest, a Guest **cannot tell which teammate in the other area dealt the damage**, so those HP drops remain **unattributed** on that Guest's counter (boss HP drops while individual player totals stay lower than total HP lost).

##### 5. Internet Instability & Known Inaccuracy Scenarios
Over PSP Ad-Hoc networking (PPSSPP / HunsterVerse / ZeroTier / Radmin VPN), network behavior and game mechanics can affect accuracy (primarily from a **Guest's** perspective):

1. **Lag, Jitter, or Packet Loss:**
   - Network instability bundles multiple hits from different hunters into one large HP update from the Host, forcing proportional weight splitting instead of 1-to-1 hit tracking.
   - Extreme latency spikes exceeding the queue lifetime (2.5s for local sync / 10s for Guest hit queue) cause queued hits to expire before the HP update arrives.
   - If a teammate's attack packet is dropped over the network, the monster's HP drops without a matching entry in the Guest's hit queue.
2. **Guest in Another Map Area:**
   - As explained above, hits occurring outside the Guest's current zone generate no local collision events on that Guest (affecting 3–4 player attribution).
3. **Poison (DoT) & Passive HP Loss:**
   - Poison ticks reduce monster HP periodically without an attack hit event, so Poison lowers the boss's HP bar without being credited to a hunter.
4. **Small Monsters, Environmental Hazards & Monster Friendly Fire:**
   - Hits from Bullfango, Vespoid, lava/traps, or another large monster cause small HP drops that the plugin intentionally detects and ignores so hunters don't steal credit for monster-inflicted damage.
5. **Barrel Bombs, Indirect Explosions & Simultaneous Crits (3–4 Player Guest):**
   - Certain explosions or Barrel Bombs whose direct player owner reference is unavailable at impact can remain unattributed.
   - During rapid 3–4 player bursts on a Guest, critical hits (Affinity +/-25%) and minor hitzone rounding can introduce slight differences compared to the Area Host's exact damage tally.

</details>

---

<details>
<summary><h4>2. GuildHallFriends (Icons in the Guild Hall)</h4></summary>

Displays status icons next to hunter names in the **Online Gathering Hall / Lobby** (both in the top-right player roster and floating overhead names), making it easy to spot who is already in your Guild Card list and who has completed all Awards.

<details>
<summary>🖼️ Preview Image & 🎬 Demo Video (Click to open)</summary>

![GuildHallFriends Preview](/images/guild_hall_friends.png)

> 🎬 **Vídeo:** [Watch GuildHallFriends Showcase](https://www.youtube.com/watch?v=89r318jUYh0)

<a href="https://www.youtube.com/watch?v=dpNDGsuwyFc">
  <img src="https://img.youtube.com/vi/89r318jUYh0/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>

</details>

#### Features
- Active **only in the Online Gathering Hall / Lobby** (automatically idle offline and during quests).
- Matches hunter names and unique player IDs (preventing confusion between players sharing the same name) against your saved list of up to **96 Guild Cards**:
  - 🐱 **Felyne Icon**: Hunter is already saved in your Guild Card list.
  - ❓ **Unknown Icon**: You do not have this hunter's Guild Card yet.
  - 🏆 **Platinum Icon (48 Awards)**: Shown for yourself or any saved Guild Card friend who has unlocked all **48 Awards**.

#### ⚙️ `plugin.ini` Options (`PSP/PLUGINS/GuildHallFriends/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = guild_hall_friends.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- No extra options are needed beyond `ULJM05500 = true/false` to toggle the mod on or off.

</details>

---

<details>
<summary><h4>3. TrapRemover (Pick Up Armed Traps)</h4></summary>

Lets you **pick up your own armed trap** during a hunt by pressing **Circle (`○`)** near it — handy whenever a monster changes zones right after you place a trap.

<details>
<summary>🎬 Demo Video (Click to open)</summary>

> 🎬 **Vídeo:** [Watch TrapRemover Showcase](https://www.youtube.com/watch?v=vrly-rxCqsU)

<a href="https://www.youtube.com/watch?v=vrly-rxCqsU">
  <img src="https://img.youtube.com/vi/vrly-rxCqsU/hqdefault.jpg" alt="Assistir demonstração do BossDPS" width="600" />
</a>


</details>

#### Features & Safety Rules
- Supports both **Pitfall Trap** and **Shock Trap**.
- Approach your armed trap and press **`○` (Circle)** with your **weapon sheathed** (works while standing, walking, or sprinting).
- Plays the native crouch animation, removes the trap cleanly in **Multiplayer** (synced for both Host and Guest), and returns **1x Trap** to your pouch.
- **Safety & Anti-Exploit Checks:**
  - **Owner-only:** in multiplayer, only the player who placed the trap can pick it up.
  - **Sheathed-only:** cannot trigger while your weapon is drawn.
  - **Pouch checks:** blocked if you already carry the same trap type or if all 24 pouch slots are full.
  - **Interrupt-safe:** if your crouch animation is interrupted (e.g., hit by a monster) before finishing, the pickup safely cancels without destroying the trap or duplicating items.

#### ⚙️ `plugin.ini` Options (`PSP/PLUGINS/TrapRemover/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = trap_remover.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- No extra options are needed beyond `ULJM05500 = true/false` to toggle the mod on or off.

</details>

---

<details>
<summary><h4>4. SharpnessIndicator (Visual Sharpness Gauge)</h4></summary>

Turns the native HUD sword icon into a real-time progressive gauge, showing exactly how much sharpness remains in your current tier before it drops — while preserving the game's original pulsing glow effect.

<details>
<summary>🖼️ Preview Image & 🎬 Demo Video (Click to open)</summary>

![SharpnessIndicator Preview](/images/sharpness_indicator_preview.png)

> 🎬 **Video:** [Watch SharpnessIndicator Showcase](https://www.youtube.com/watch?v=k0K0NtrS6yk)

<a href="https://www.youtube.com/watch?v=k0K0NtrS6yk">
  <img src="https://img.youtube.com/vi/k0K0NtrS6yk/hqdefault.jpg" alt="Watch SharpnessIndicator Showcase" width="600" />
</a>

</details>

#### Features
- Active **only during quests** and **only while a melee weapon (Blademaster)** is equipped (Gunner weapons — Light Bowgun, Heavy Bowgun, and Bow — have no sharpness and remain untouched).
- Progressively drains the colored blade and pulsing glow **from right to left** (from the tip toward the guard) in proportion to remaining sharpness in the current tier, leaving the spent portion **dark/unlit** while keeping the handle and guard intact.
- Uses smooth sub-pixel edge shading on the active tip so every hit provides clear visual feedback even on very long sharpness bars.
- Automatically respects each weapon's exact sharpness table, armor skills such as **Sharpness +1** and **Razor Sharp / Sharp Sword**, natural mid-tier maximums, and the game's **Purple** sharpness cap.
- Instantly refills as you sharpen with a **Whetstone**.
- Runs 100% locally on your own HUD with zero multiplayer interference.

#### ⚙️ `plugin.ini` Options (`PSP/PLUGINS/SharpnessIndicator/plugin.ini`)

```ini
[options]
version = 1
type = prx
filename = sharpness_indicator.prx
ModVersion = 1.0
Author = Romuleto

[games]
ULJM05500 = true
```

- No extra options are needed beyond `ULJM05500 = true/false` to toggle the mod on or off.

</details>

</details>
