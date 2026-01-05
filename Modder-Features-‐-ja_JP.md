# モッダー機能
Mod製作者向けの機能の説明です。

## アニメーションのオーバーライド

Kenshiは、リンクしたskeletonファイルのアニメーションを同名の場合、以下の優先順位で再生します。
* アニメーション
  * 先にリンクしたサブskeleton
  * サブskeletonにない場合は、メインskeleton
* 再生時間
  * 後にリンクしたサブskeleton
  * サブskeletonにない場合は、メインskeleton

※メインskeletonは、meshファイルが参照するskeletonファイル

※サブskeletonは、RACE・CHARACTER・ANIMAL_CHARACTERのanimation filesで追加したskeletonファイル

アニメーションと再生時間で優先順位が異なっているため、サブskeletonのアニメーションを別のサブskeletonでオーバーライドする時に正しく再生できない不具合が発生します。
本プラグインは再生時間の優先順位をアニメーションと同じにすることで正しくオーバーライド可能にしています。

### サブskeletonの追加順序
animation filesをmod Indexの降順にクイックソートして追加します。mod Indexは、バニラデータを含めたロードオーダーの順で0,1,2...が設定されます。例えば5番目に読み込まれたModが作成したANIMATION_FILEのmod Indexは5です。

「Project -Ultimate Anim Patch-」形式のパッチModは、全て同じmod indexになります。サブskeletonのアニメーションをオーバーライドするModがこの形式のパッチに含まれると動作不良を引き起こします。