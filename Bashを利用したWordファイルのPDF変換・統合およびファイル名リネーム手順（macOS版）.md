# Bashを利用したWordファイルのPDF変換・統合およびファイル名リネーム手順（macOS版）

## 概要
本記事では、macOS環境で以下の一連の作業をbashスクリプトで自動化する方法を紹介します。

- **WordファイルのPDF変換**  
  LibreOfficeのヘッドレスモードを利用して、`.doc`/`.docx`ファイルをPDF形式に変換します。

- **PDFファイルの統合**  
  `pdfunite`（popplerに含まれるツール）またはGhostscriptを使用して、複数のPDFをひとつにまとめます。

- **ファイル名のリネーム**  
  余分なアンダースコアを整理し、見やすいファイル名に変更します。

## 前提条件
以下のツールが必要です。Homebrewを利用してインストールしてください。

- **Homebrew**  
  [[Homebrew公式サイト](https://brew.sh/)](https://brew.sh/)の手順に従いインストールしてください。

- **LibreOffice**（PDF変換用）  
- **poppler**（PDF統合用の`pdfunite`含む）  
- **Ghostscript**（代替のPDF統合ツール）  
- **rename**（Perl版、ファイル名リネーム用）

## 必要なパッケージのインストール
ターミナルで以下のコマンドを実行して、必要なパッケージをインストールします。

```bash
# LibreOffice（PDF変換用）
brew install --cask libreoffice

# poppler（pdfuniteを含む）
brew install poppler

# Ghostscript（PDF統合の代替手段として）
brew install ghostscript

# rename（Perl版、ファイル名リネーム用）
brew install rename
```

## ファイル名のリネーム
以下は、余分なアンダースコアを整理するための手順です。  
サンプルファイル名例:
```
パンフ___田中_.pdf
パンフ___次郎__docs.doc
パンフ___小太郎.doc
...
```

### Perl版renameコマンドを利用する方法
1. **連続するアンダースコアを1つにまとめるテスト実行**  
   実際に変更する前に、`-n` オプションでテストします。

   ```bash
   rename -n 's/_+/_/g' *
   ```

2. **拡張子直前のアンダースコアを削除するテスト実行**  
   末尾の不要なアンダースコアを取り除きます。

   ```bash
   rename -n 's/_+(\.[^.]+)$/\1/' *
   ```

3. テスト結果に問題がなければ、`-n` を外して実行してください。

### bashスクリプトを利用する方法
以下のスクリプトは、sedを用いて各ファイル名内の連続アンダースコアを1つに縮小し、拡張子直前のアンダースコアを削除します。

```bash
#!/bin/bash
for f in *; do
  # 連続するアンダースコアを1つに置換
  new=$(echo "$f" | sed -E 's/_+/_/g')
  # 拡張子の直前のアンダースコアを削除
  new=$(echo "$new" | sed -E 's/_+(\.[^.]+)$/\1/')
  # ファイル名が変わる場合のみmvを実行（まずは確認用にecho）
  if [ "$f" != "$new" ]; then
    echo mv -i "\"$f\"" "\"$new\""
    # 確認後、echoを外して実際にリネーム
    # mv -i "$f" "$new"
  fi
done
```

## WordファイルのPDF変換
LibreOfficeのヘッドレスモードを利用して、WordファイルをPDFに変換します。  
※ macOSではLibreOfficeは通常GUIアプリケーションですが、コマンドラインからの変換も可能です。

### 単一ファイルの変換
以下のコマンドで `example.docx` をPDFに変換します。

```bash
/Applications/LibreOffice.app/Contents/MacOS/soffice --headless --convert-to pdf example.docx
```

### 複数ファイルの一括変換
forループを利用して、カレントディレクトリ内の全Wordファイル（`.doc` と `.docx`）を変換する例です。

```bash
for file in *.docx *.doc; do
  /Applications/LibreOffice.app/Contents/MacOS/soffice --headless --convert-to pdf "$file"
done
```

## PDFファイルの統合
変換後に生成されたPDFファイルを、以下のいずれかの方法で統合します。

### pdfunite（popplerに含まれるツール）を利用する方法

```bash
pdfunite file1.pdf file2.pdf merged.pdf
```

複数のPDFファイルを結合する場合は、ワイルドカードを利用しても可能です。

```bash
pdfunite *.pdf merged.pdf
```

### Ghostscriptを利用する方法
Ghostscriptを使ってPDFを統合する場合の例です。

```bash
gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -sOutputFile=merged.pdf file1.pdf file2.pdf
```

## 全体のワークフロー例
以下は、ファイル名のリネーム、WordファイルのPDF変換、PDF統合をまとめたワークフローのサンプルスクリプトです。

```bash
#!/bin/bash
# --- ファイル名リネーム ---
for f in *.docx *.doc; do
  new=$(echo "$f" | sed -E 's/_+/_/g' | sed -E 's/_+(\.[^.]+)$/\1/')
  if [ "$f" != "$new" ]; then
    mv -i "$f" "$new"
  fi
done

# --- WordファイルをPDFに変換 ---
for file in *.docx *.doc; do
  /Applications/LibreOffice.app/Contents/MacOS/soffice --headless --convert-to pdf "$file"
done

# --- 生成されたPDFファイルを統合 ---
pdfunite *.pdf merged.pdf
```

※ 実行前に、作業対象ファイルのバックアップを推奨します。

## 注意事項
- **環境依存:** 各ツールのパスやオプションはシステム環境によって異なる場合があるため、実行前に確認してください。  
- **テスト実行:** renameやファイル変換の際は、まずテスト実行（例えば`-n`オプションの利用やecho出力）で動作を確認してから本実行してください。  
- **バックアップ:** 大切なファイルの場合は、操作前にバックアップを取るなど、慎重に作業を行ってください。

## 参考リンク
- [[Homebrew公式サイト](https://brew.sh/)](https://brew.sh/)
- [[LibreOffice公式サイト](https://www.libreoffice.org/)](https://www.libreoffice.org/)
- [[poppler (pdfunite)](https://poppler.freedesktop.org/)](https://poppler.freedesktop.org/)
- [[Ghostscript公式サイト](https://www.ghostscript.com/)](https://www.ghostscript.com/)

---

以上の手順を参考に、macOS上でのWordファイルのPDF変換、PDF統合、及びファイル名リネームの自動化を実現してください。