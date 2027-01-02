# 開發日誌 / Devlog / 開発日誌

每天的紀錄都有中文、英文、日文三個版本，內容相同。
Each entry is written in Chinese, English and Japanese with the same content.
各記録は中国語・英語・日本語で、内容は同じです。

## 2027-01-02（第 2 天 / Day 2 / 2日目）

![主城畫面 / Home screen / ホーム画面](screenshots/2027-01-02_home.png)

![1-3 戰場修改前後 / Stage 1-3 before and after / ステージ1-3の変更前後](screenshots/2027-01-02_stage1-3_before_after.png)

### 中文

- 做好主城首頁和角色裝備頁，換上新的背景、框線和圖示。
- 裝上三首背景音樂，加入音量設定。
- 完成第一章 1-1 到 1-5 的正式關卡。1-5 頭目會在戰鬥中切換屬性，打贏後可以進行第一次核心建造。
- 每次調整難度，都讓電腦自動跑 200 場。目前開局隊伍從 1-1 連續打到 1-5 的過關率是 97%。
- 改善戰鬥畫面：加上戰場地板，讓敵我更容易分辨，傷害數字不再疊在一起。
- 完成五位戰姬的立繪和俯視圖，以及 17 款載具底圖，還沒裝進遊戲。畫面上的角色目前仍是色塊。
- 決定了「擊倒」的規則：被重擊或大招打倒時會擊退並短暫暈眩，起身後有一段時間不會再被擊倒。
- 美術和音樂使用 AI 工具製作，程式由 AI 協助撰寫，玩法和方向由開發者決定。
- 下一步：把戰姬和載具的圖裝進戰鬥。

### English

- Finished the home screen and the character equipment page, with new backgrounds, frames and icons.
- Added three background music tracks and volume settings.
- Finished the regular versions of Chapter 1, stages 1-1 to 1-5. The 1-5 boss changes type during the fight, and beating it unlocks the first Core Build.
- After each balance change, the computer plays 200 battles automatically. The starting team currently clears 1-1 through 1-5 in a row 97% of the time.
- Improved the battle view: battlefield floors, clearer allies and enemies, and damage numbers that no longer overlap.
- Finished portraits and top-down art for five Valkyries, plus base art for 17 vehicles. None of it is in battle yet, so characters still appear as colored shapes.
- Decided the knockdown rules: heavy hits and ultimates push the target back and stun it briefly, and it cannot be knocked down again for a while after getting up.
- Art and music are made with AI tools, and code is written with AI assistance. The developer decides the gameplay and direction.
- Next: put the Valkyrie and vehicle art into battle.

### 日本語

- ホーム画面とキャラクター装備画面が完成し、新しい背景・枠・アイコンに差し替えました。
- BGMを3曲追加し、音量設定を入れました。
- 第1章の1-1から1-5まで、通常版のステージが完成しました。1-5のボスは戦闘中に属性が変わり、倒すと初めてのコア建造ができます。
- 難易度を調整するたびに、コンピューターで200戦を自動で実行しています。現在、初期チームが1-1から1-5まで連続でクリアできる確率は97%です。
- 戦闘画面を改善しました。戦場の床を追加し、敵と味方を見分けやすくし、ダメージの数字が重ならないようにしました。
- 戦姫5人の立ち絵と見下ろし型の画像、車両17種類の基本画像が完成しました。まだ戦闘には入れていないため、キャラクターは色付きの図形で表示されます。
- 「ダウン」のルールを決めました。強攻撃や必殺技で倒されると、後ろに飛ばされて短時間スタンします。起き上がった後はしばらくダウンしません。
- アートと音楽はAIツールで制作し、プログラムはAIの支援を受けて書いています。遊び方と方向性は開発者が決めています。
- 次の予定：戦姫と車両の画像を戦闘に入れます。

## 2027-01-01（第 1 天 / Day 1 / 1日目）

![第一天的色塊版戰鬥 / Day 1 battle prototype / 1日目の戦闘試作](screenshots/2027-01-01_battle_prototype.png)

### 中文

- 建立空白的 RPG Maker MZ 專案。
- 做出色塊版戰鬥：四人小隊全自動作戰，有劍、砲、空三種類型互相剋制，每位戰姬有自己的大招。
- 試玩後改善動作：加快前往下一波的速度，加入劍型衝鋒和各自的保命技。
- 完成開局流程：第一次挑戰 1-5 會輸給頭目，回基地補充隊友和裝備，再從 1-1 打回去獲勝。

### English

- Created a blank RPG Maker MZ project.
- Built a battle prototype with colored shapes: a squad of four fights fully automatically, with three types (Sword, Cannon, Air) that counter each other, and every Valkyrie has her own ultimate.
- Improved movement after playtesting: faster travel between waves, a charge for Sword types, and a survival skill for each Valkyrie.
- Finished the opening: you lose to the boss on your first try at 1-5, return to base for a new teammate and equipment, then fight back from 1-1 and win.

### 日本語

- 空のRPGツクールMZプロジェクトを作成しました。
- 色付きの図形で戦闘の試作を作りました。4人の小隊が全自動で戦い、剣・砲・空の3タイプに相性があり、戦姫それぞれに必殺技があります。
- テストプレイの後、動きを改善しました。次のウェーブへの移動を速くし、剣タイプの突撃と、戦姫ごとの生存スキルを追加しました。
- 序盤の流れが完成しました。最初の1-5ではボスに負け、基地に戻って仲間と装備を補充し、1-1から再び進んで勝利します。
