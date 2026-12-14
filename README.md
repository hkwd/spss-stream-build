# spss-model-build

IBM Bob 用のスキルです。CSV を入力に、SPSS Modeler の予測モデル（時系列予測、回帰、分類、クラスタリングなど）のストリームを Jython スクリプトで構築し、実行して保存するところまでを行います。

## 必要なもの

- IBM SPSS Modeler 18.5 以上（`clemb.exe` が使えること）
- [spss-clemb-mcp](https://github.com/hkwd/spss-clemb-mcp)（スクリプトの実行に使う MCP サーバー）
- 任意: [ibm-docs-mcp](https://github.com/hkwd/ibm-docs-mcp)（ノードのプロパティを IBM Docs で調べる）

## 導入

Bob のグローバル領域に clone します。

```powershell
git clone https://github.com/hkwd/spss-model-build.git "$env:USERPROFILE\.bob\skills\spss-model-build"
```

更新は、そのフォルダで `git pull` します。

## 使い方

Bob に、たとえば次のように依頼します。

- 「この CSV で需要予測のストリームを作って」
- 「分類モデルを作りたい」
- 「Expert Modeler で時系列予測して」

スキルは `SKILL.md` の手順に従い、CSV の構造を読み、モデルノードを選び、ストリームを構築して実行・保存します。

## 構成

| ファイル | 内容 |
|---|---|
| `SKILL.md` | スキル本体。手順、ノード別のテンプレート、よくあるエラーと対処 |
