## ロードオーダーはどうすればいいですか？

現時点ではロードオーダーの指定はありません。

## この機能を追加できますか？

ものによります。追加されたらラッキー程度に考えた方がいいです。

## RE_Kenshiの設定ボタンがプラグインのタブに移動しました

仕様です。RE_Kenshiは設定ボタンを最後尾のタブに配置します。

## 設定をデフォルトに戻したいです

   `KenshiExtensionPlugin.dll`と同じフォルダにある`kep_settings.json`を削除してゲームを起動するとデフォルト設定になります。

   インストール方法によってフォルダの場所が異なります。

   - Steamワークショップ経由でインストールした場合

     `(SteamLibrary folder)\steamapps\workshop\content\233860\3638161797\plugin`

   - マニュアルでインストールした場合

     `Kenshi\mods\KenshiExtensionPlugin\plugin`

## RE_Kenshi.exeでゲームを起動するとSteam dllエラーが発生してワークショップのModが使えない

Steamクライアントを起動してからRE_Kenshi.exeを実行してください。

## RE_Kenshi.exeでゲームを起動すると映像がカクつく

GPUドライバはRE_Kenshi.exeがKenshiであると認識しないため、プロファイルがいつもと違う値になっている可能性があります。
この場合は、NVIDIA APPやAMD SoftwareでRE_Kenshi.exeのプロファイルを追加し、元々あるKenshiのプロファイルと同じ値にすると改善されます。

プロファイルの追加が難しい場合は、kenshi_x64.exeとRE_Kenshi.exeをバックアップしてからRE_Kenshi.exeの名前をkenshi_x64.exeに変更して通常の方法でゲームを起動してください。(GOG版はkenshi_x64.exeではなくkenshi_GOG_x64.exe)

## フリーカメラが使えない

諸事情によりRE_Kenshiバージョン0.3.0は、Kenshiのバージョンが1.0.65になります。今のところ、フリーカメラを使いたい場合は、RE_KenshiのModプラグインを諦めるしかないです。

## なんかクラッシュする

Kenshi自体の問題でランダムなクラッシュが発生します。バージョン0.11.0から主なクラッシュ原因を修正する機能を追加していますが、全ての原因を修正することは困難です。

当然のことながら、このプラグインが原因の可能性もあるので、調査依頼はバグレポートを提出してください。
