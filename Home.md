# Minecraft Werewolf Light

このデータパックは、パーティゲーム「汝は人狼なりや？」を元にしたマイクラのPvPです。

## 注意
 - ゲームステージは各々で用意してください。
 - 会話ツールは各々で用意してください。
 - ゲーム中、Tabキーを押さないでください
 （生死が分かってしまうため）

## ゲームの流れ
ゲームの有効人数は、3人以上です。

推奨人数は、7人～11人です。
 1. プレイヤーが揃ったら `/function #mwj:start` というコマンドを実行します。
 2. コマンドを実行したプレイヤーは、インベントリ上で[初期設定](#初期設定)を行います。
 3. 潜伏時間が開始されます。
 4. ゲームスタート。
    - 役職の人数内訳が表示されます。
    - プレイヤーには、一撃必殺の弓矢、杖(レッドストーントーチ)、特殊アイテム1つが配布されます。
    - 通常の人狼と違い、全員が常に人を殺すことが可能。なお死んだ場合、発言禁止となる。
 5. どちらかの陣営が勝利条件を満たしたとき、ゲームが終了します。
 6. ゲーム終了時、役職の内訳と生存者、死亡記録が表示される。
ゲームを中断する場合は `/function #mwj:stop` というコマンドを打ち込む。

### 初期設定
ゲームのカスタマイズ性向上のため、初期設定フェーズを180秒設けています。  
以下の項目を設定できます。
 - [役職欠け](#役職欠け)
   - 役職欠けありか、なしかを選択できます。
 - [配役設定](#配役設定)
   - 配役設定を自動にするか、手動にするかを選択できます。
 - 潜伏時間
   - ゲーム開始前の隠れるための時間を選択できます。
   - 選択肢 : 15/30/60/90/120/180/300秒
 - 発光時間
   - ゲーム終了何秒前(制限時間の残り何割)に生存者全員が発光するかを選択できます。
   - 選択肢 : 0/1/2/3/5/8/10割
 - 制限時間
   - ゲームの制限時間を選択できます。
   - 選択肢 : 5/10/15/20/25/30/60分
 - [ゲームモード(人狼勝利条件)](#ゲームモード人狼勝利条件)
   - 人狼陣営の勝利条件を選択できます。
   - 選択肢 : 通常人狼/村人2人生存/殲滅モード
 - [追加特殊アイテム](#配布アイテム)
   - どの特殊アイテムを追加するか選択できます。
 - [追加役職](#役職)(8人以上の時)
   - 村人の枠と引き換えに追加する役職を選択できます。

### 役職欠け
ゲーム参加者数より、1人多い状態で役職が用意されます。

ゲーム開始時に、人外(人狼/賢狼/白狼/羽衣狐/猫又)以外の役職からランダムで1つの役職が欠けます。

### 配役設定
配役設定を自動にすると、デフォルトの役職割り振りがされます。

配役設定を手動にすると、コマンドを実行したプレイヤーが役職の割り振りを決定できます。

### ゲームモード(勝利条件)
 - 村人陣営 (村人/共有者/パン屋/予言者/偽予言者/賢者/霊媒師/探偵/赤ずきん/猫又)
   - 勝利条件 : **人狼陣営の全滅**
 - 人狼陣営 (人狼/賢狼/白狼/狂人/狂信者)  
    人狼陣営の勝利条件は、3つのモードから選択可能。
   - 通常人狼モード
     - 勝利条件 : **村人陣営を人狼陣営の人数以下にすること**
   - 村人2人生存モード
     - 勝利条件 : **村人陣営が2人以下にすること**
   - 殲滅モード
     - 勝利条件 : **村人陣営の全滅**
 - 羽衣狐陣営 (羽衣狐/背徳者)
   - 勝利条件 : **村人/人狼どちらかの陣営が勝利条件達成時に生存**
 - 怪盗
   - 勝利条件 : **盗んだ役職の勝利条件**に依存

## 配布アイテム
各自、以下のアイテムが配布されます。
 - 一撃必殺の弓
 - 矢
 - 杖(レッドストーントーチ)
 - 特殊アイテム1つ
   - [棒](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#棒)
   - [不死のトーテム](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#不死のトーテム)
   - [即死の残留ポーション](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#即死の残留ポーション)
   - [エンダーパール](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#エンダーパール)
   - [ダイヤモンドのクワ](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#ダイヤモンドのクワ)
   - [エリトラ](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#エリトラ)
   - [フラッシュバン](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#フラッシュバン雪玉)
   - [透明化のポーション](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#透明化のポーション)
   - [俊敏のポーション](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#俊敏のポーション)
   - [跳躍のポーション](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#跳躍のポーション)
   - [トライデント](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#トライデント)
   - [コンカッション地雷](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#コンカッション地雷ハチミツブロック)
   - [クロスボウ](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#クロスボウ)
   - [スティッキー地雷<sub>(MC1.15以降)</sub>](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#スティッキー地雷ハチミツブロック-mc115以降)
   - [テレポーター<sub>(MC1.16以降)</sub>](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#テレポーターランタン魂のランタン-mc116以降)
   - [ねじれツタ<sub>(MC1.16以降)</sub>](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item#ねじれツタ-mc116以降)

アイテムの詳細説明は[こちら][Item]。

## 役職
役職は、以下の13役職です。
 - 村人陣営
   - [村人](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#村人)
   - [共有者](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#共有者)
   - [パン屋](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#パン屋)
   - [予言者](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#予言者)
   - [偽予言者](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#偽予言者)
   - [賢者](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#賢者)
   - [霊媒師](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#霊媒師)
   - [探偵](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#探偵)
   - [怪盗](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#怪盗)
   - [赤ずきん](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#赤ずきん)
   - [猫又](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#猫又)
 - 人狼陣営
   - [人狼](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#人狼)
   - [賢狼](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#賢狼)
   - [白狼](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#白狼)
   - [狂人](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#狂人)
   - [狂信者](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#狂信者)
 - 羽衣狐陣営
   - [羽衣狐](https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#羽衣狐)
   - [背徳者]　(https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role#背徳者)

役職の詳細説明は[こちら][Role]。

### 人数内訳
役職の人数は、サーバに存在しているプレイヤー数に応じて増減します。

役職の人数内訳は[こちら][Role-Breakdown]。

[1]:https://www.youtube.com/channel/UCIZzHNbzlIskx3TxGznRyYg
[2]:https://youtu.be/X9nXLUE6ZIY
[3]:https://dic.nicovideo.jp/id/5501981 
[Role-Breakdown]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role-Breakdown
[Role]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role
[Item]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item
[Item-Breakdown]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item-Breakdown