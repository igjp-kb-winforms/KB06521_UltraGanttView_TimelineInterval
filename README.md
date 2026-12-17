# UltraGanttView タイムラインセクションの表示間隔を設定する

UltraGanttView のタイムラインセクションの表示間隔を設定するサンプルです。
表示間隔は、`TimelineSettings` の `PrimaryInterval` と `AdditionalIntervals` で設定します。
このサンプルでは、30 分単位の `TimeInterval` を主間隔にし、1 日単位の `DateInterval` を追加の間隔として加えています。

詳しい解説は、KB 記事「[UltraGanttView タイムラインセクションの表示間隔を設定する](https://kb.jp.infragistics.com/?p=6521)」を参照してください。

## ポイント

- [Form1.cs](UltraGanttView/Form1.cs): コンストラクターで、プロジェクトとタスクを作成して `UltraGanttView` に設定したあと、`TimelineSettings.PrimaryInterval` に 30 分の `TimeInterval` を、`AdditionalIntervals` に 1 日の `DateInterval` を設定しています。ヘッダーの書式、勤務時間と勤務時間外の背景色、列幅も設定しています。

## 実行方法

Visual Studio でソリューション `UltraGanttView.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms v21.1 (Infragistics4.Win.UltraWinGanttView.v21.1 など) を参照しています。参照先の DLL は含まれていないため、Infragistics Ultimate UI for Windows Forms をインストールしたうえで、参照を解決してください。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
