# ダンジョン

ワールドには **3種類のダンジョン** があり、それぞれのゲートから中に入れます。どのダンジョンも、最深部にはボスが待っています。

<Shots :images="['dungeon_gate_1.webp', 'dungeon_gate_2.webp', 'dungeon_gate_3.webp']" alt="ダンジョンのゲート" />

## ロール {#role}

ダンジョンに入る前に **ロール** を1つ選びます(出るまで変えられません)。効果はダンジョンの中だけです。

| ロール | ダンジョンの中での効果 | 専用アイテム |
| --- | --- | --- |
| タンク | ハートが2つ増える | 守護の大盾 |
| ヒーラー | ダウンした仲間を起こすのが速い | 癒しの杖 |
| アタッカー | 足が速くなる | 勇者の大剣 |
| メイジ | 弾が当たった敵が遅くなる | 黒魔の書 |

### 専用アイテム {#role-item}

ダンジョンの中で、そのロールを選んでいるときだけ使える武器です。レシピ本はスキルツリーで手に入ります。

- **使う** と1つ目のスキル、**しゃがみながら使う** と2つ目のスキルが出ます(内容はアイテムの説明に出ます)。
- 着ている防具が強いほど、強くなります。

<div class="ss-item">

### ![](/game/textures/items/role/tank.png){.hicon} 守護の大盾(タンク) {#tank}

<Recipe tag="crafting_recipe_role_tank" />
</div>

<div class="ss-item">

### ![](/game/textures/items/role/healer.png){.hicon} 癒しの杖(ヒーラー) {#healer}

<Recipe tag="crafting_recipe_role_healer" />
</div>

<div class="ss-item">

### ![](/game/textures/items/role/attacker.png){.hicon} 勇者の大剣(アタッカー) {#attacker}

<Recipe tag="crafting_recipe_role_attacker" />
</div>

<div class="ss-item">

### ![](/game/textures/items/role/mage.png){.hicon} 黒魔の書(メイジ) {#mage}

<Recipe tag="crafting_recipe_role_mage" />
</div>

## 魔法石 {#magic-stone}

ダンジョンで手に入る魔法石を専用アイテムに1つはめると、スキルの性能が変わります(強くなる分、少し弱くなるところもあります)。

| 魔法石 | 伸びるもの |
| --- | --- |
| ![](/game/textures/items/role/stone_red.png){.hicon} 赤の魔法石 | 強さ |
| ![](/game/textures/items/role/stone_blue.png){.hicon} 青の魔法石 | 時間(効果の長さ・待ち時間) |
| ![](/game/textures/items/role/stone_green.png){.hicon} 緑の魔法石 | 範囲 |

<div class="ss-item">

### ![](/game/textures/icon/magic_stone_table.png){.hicon} 魔法石の台 {#magic-stone-table}

専用アイテムを持って触ると、魔法石をはめたり外したりできます。レシピ本はスキルツリーで手に入ります。

<Recipe tag="crafting_recipe_magic_stone_table" />
</div>
