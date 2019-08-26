# Minecraft Werewolf Light

このデータパックは「汝は人狼なりや？」を元にした   
__「我々式マイクラ人狼」__
を再現したものです。

詳しいルール説明などは
 - [〇〇の主役は我々だ！][1]様の[動画][2]
 - 有志作成の[ニコ大百科][3]
を参照しています。

## 必要条件
 - ゲームステージは各々で用意してください。
 - 会話ツールは各々で用意してください。
 - ゲーム中、Tabキーを押さないでください
 （生死が分かってしまうため）

## ルール説明
 1. プレイヤーは、人狼陣営・村人陣営の2つのチームに分けられる。
 2. プレイヤーは全て、一撃必殺の弓を持っている。
 3. プレイヤーには、特殊アイテムが1つ配られる。
 4. 通常の人狼と違い、全員が常に人を殺すことが可能。なお死んだ場合、発言禁止となる。
 5. どちらかの陣営が勝利条件を満たしたとき、ゲームが終了。

### ゲームの流れ
ゲームの有効人数は、3人～14人。

推奨人数は、7人～11人。
 1. プレイヤーが揃ったら `/function #mwj:start` というコマンドを打ち込む。
 2. 10秒のカウントダウンが始まる。
 3. スタート。役職の人数内訳が表示される。
 4. どちらかの陣営が全滅した時ゲームが終了になる。
 5. ゲーム終了時、役職の内訳と生存者、死亡記録が表示される。
ゲームを中断する場合は `/function #mwj:stop` というコマンドを打ち込む。

## 勝利/敗北条件
 - 村人陣営
   - 勝利条件 : 人狼の全滅。
   - 敗北条件 : 村人陣営(猫又除く)が **残り1人** になってしまうこと。
 - 人狼
   - 勝利条件 : 村人陣営(猫又除く)を **残り1人** にすること。
   - 敗北条件 : 人狼の全滅。
 - 狂人
   - 勝利条件 : 人狼が勝利した際、**生き残っている**こと。

## 役職
役職は、村人・預言者・霊媒師・人狼・狂人・猫又・共有者・探偵です。   

役職の詳細説明は[こちら][Role]。

## 人数内訳
役職の人数は、サーバに存在しているプレイヤー数に応じて増減します。

役職の人数内訳は[こちら][Role-Breakdown]。

## 配布アイテム
各自、攻撃アイテム・役職アイテム(杖)・特殊アイテム1つが配られます。

アイテムの詳細説明は[こちら][Item]。

## 特殊アイテム内訳
配布される特殊アイテムは、プレイヤー数に応じて決まっています。

アイテムの内訳は[こちら][Item-Breakdown]。

[1]:https://www.youtube.com/channel/UCIZzHNbzlIskx3TxGznRyYg
[2]:https://youtu.be/X9nXLUE6ZIY
[3]:https://dic.nicovideo.jp/id/5501981 
[Role-Breakdown]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role-Breakdown
[Role]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Role
[Item]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item
[Item-Breakdown]:https://github.com/KizahashiLuca/minecraft_werewolf_light_japanese/wiki/Item-Breakdown