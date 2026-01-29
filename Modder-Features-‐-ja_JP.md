# モッダー機能

Mod製作者向けの機能の説明です。

プラグインが使用する独自の項目は、FCS_extendedを使用するか、付属のfcs.defをマージするとFCSで設定可能になります。

## アニメーションのオーバーライドを修正

Kenshiは、リンクしたskeletonファイルのアニメーションを同名の場合、以下の優先順位で再生します。
- アニメーション
  - 先にリンクしたサブskeleton
  - サブskeletonにない場合は、メインskeleton
- 再生時間
  - 後にリンクしたサブskeleton
  - サブskeletonにない場合は、メインskeleton

※メインskeletonは、meshファイルが参照するskeletonファイル

※サブskeletonは、RACE・CHARACTER・ANIMAL_CHARACTERのanimation filesで追加したskeletonファイル

アニメーションと再生時間で優先順位が異なっているため、サブskeletonのアニメーションを別のサブskeletonでオーバーライドする時に正しく再生できない不具合が発生します。
本プラグインは再生時間の優先順位をアニメーションと同じにすることで正しくオーバーライド可能にしています。

### サブskeletonの追加順序

animation filesをmod Indexの降順にクイックソートして追加します。mod Indexは、バニラデータを含めたロードオーダーの順で0,1,2...が設定されます。例えば5番目に読み込まれたModが作成したANIMATION_FILEのmod Indexは5です。

「Project -Ultimate Anim Patch-」形式のパッチModは、全て同じmod indexになります。サブskeletonのアニメーションをオーバーライドするModがこの形式のパッチに含まれると動作不良を引き起こします。

## ユニークキャラクターのスポーンを修正

オーバーライド時に`TOWN`の`residents`のユニークNPCが確実に再出現するようになります。また、`TOWN`の`bar squads`のユニークNPCも再出現可能になります。

`CHARACTER`の`unique replacement spawn`から出現するキャラクターもユニークチェックの対象になります。
ただし、そのキャラクター自身を`CHARACTER`の`unique replacement spawn`に設定している場合は、以下の条件を満たすと複数出現します。
- 生存している
- ホームタウンが出現済みのキャラクターと異なる

## 街のオーバーライドを修正

以下の`TOWN`の設定が正常にオーバーライドされます。
- `is public` (街の公開設定)
- `no-foliage range` (岩や木の除去範囲)
- `type` (村や廃墟等の設定)
- `town radius mult` (範囲の乗数) (*1)

  *1 `type`が街の範囲に影響するため、`TOWN`の`town radius mult`もオーバーライドの対象に追加しています。
  - `TOWN_TOWN` = 2500
  - `TOWN_VILLAGE` = 937.5
  - `TOWN_RUINS` = 875
  - `TOWN_POI` = 437.5
  - `TOWN_NEST_MARKER` = 0
  - `TOWN_NULL` = 0
  - `TOWN_NEST` = 625 (`town radius mult`は無効)
  - その他 = 1250

### 街名のオーバーライド

`TOWN`の`town name override`をTrueにすると名前が変化します。

## ブループリントのテクスチャを修正

`RESEARCH`の`blueprint item`に設定した`ITEM`の`material`が設計図のメッシュに割り当てられます。

## プレイヤーの関与を有効化

`WORLD_EVENT_STATE`の`player involvement`が正常に機能します。

> [!NOTE]
> `WORLD_EVENT_STATE`の`player involvement`をTrueにすると、生存以外の条件(`NPC is`が1以外または`NPC is NOT`が1)はプレイヤーが関与した場合のみ、`world state`の条件が成立します。

## キャラクター解雇

所属先は`CONSTANTS`の`ex player faction`で設定します。リストの下を優先し、未定義の場合は、テックハンターです。

> [!WARNING]
> 存在しない勢力またはプレイヤーの勢力を設定した場合は無所属になります。

## 拡張機能: アイテム炉

`BUILDING_FUNCTIONALITY`の`flags`を1にすると以下の機能が利用できます。

### インベントリのサイズ・スタック数の調整

以下の`BULDING`の設定を調整できます。
- `stackable bonus minimum` (デフォルトは10)
- `stackable bonus mult` (デフォルトは1)
- `storage size height` (デフォルトは7)
- `storage size width` (デフォルトは12)

### 収納アイテムを制限

一般的な収納容器と同様に`BULDING`の`limit inventory`や`itemtype limit`で収納アイテムを制限できます。

### 生成量の基準アイテムを変更

`BUILDING_FUNCTIONALITY`の`furnace ingredients`で生成量の基準となるアイテムを鉄以外に変更できます。

## 拡張機能: 種族の装備制限

`LIMB_REPLACEMENT`の`races`と`races execlude`で装備可能な種族を制限できます。

> [!NOTE]
> 武器とクロスボウはいずれ対応予定です。(インベントリのセットアップ関数を再実装する必要があるので、時間がかかると思います)

## 拡張機能: 体格制限

`RACE`の以下の設定項目で種族・性別ごとに設定できます。未設定の場合は、グローバル設定を使います。
- `bulk max female`
- `bulk min female`
- `bulk max male`
- `bulk min male`

## 拡張機能: 待機ポーズ

外見がランダムなNPCの待機ポーズが`RACE`の`idle stances`から抽選できます。val0は相対的な確率です。

`FACTION`の`idle stances`は`RACE`の`idle stances`のval0を上書きします。

## 拡張機能: エイムアニメーション

エイムアニメーションを`CROSSBOW`の`aim anim`のアニメーションに変更できます。

## 名声値を保存

ダイアログの`DA_AFFECT_REPUTATION`で増減させた名声値がゲームの再起動で初期化されないようになり、条件DC_RELATIONSを永続化できます。

## 拡張機能: 動物の防具

追加されたスロットは`ATTACH_BODY`です。人間と同様の設定方法で初期装備を指定できます。

> [!NOTE]
> `Kenshi_InventoryAnimalWindow.layout`で以下のウィジェットを調整できます。
> - `lbArmor`
> - `armour`

## 拡張機能: アイテム製作

`BUILDING_FUNCTIONALITY`の`weapon types`で製造可能な武器を制限できます。`WEAPON`の`custom model`をTrueにすると`BUILDING_FUNCTIONALITY`の`weapon types`の指定が必須になります。

`BUILDING_FUNCTIONALITY`の`limit weapon models`をTrueにすると大成功時のモデルを`BUILDING_FUNCTIONALITY`の`weapon crafts`のモデルに制限できます。

## 拡張機能: 武器

`MATERIAL_SPECS_WEAPON`に以下の補正を設定できます。

- `cut damage mod`

  斬撃ダメージの乗数。0以下は無効。

- `blunt damage mod`

  打撃ダメージの乗数。0以下は無効。

- `bleed damage mod`

  出血の乗数。0以下は無効。

- `indoors mod`

  屋内ボーナスに加算。

- `length mod`

  リーチの乗数。0以下は無効。

- `combat weight mod`

  `打撃ダメージ * 40`で算出した必要筋力の乗数。0以下は無効。
