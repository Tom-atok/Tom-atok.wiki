## nbstripout 使用ガイド (macOS M3)

`nbstripout` は Jupyter Notebook の出力を削除し、バージョン管理システムで追跡する際にノートブックのサイズを小さくし、変更履歴を見やすくするツールです。このガイドでは、特定のプロジェクトごとに設定を行う方法について説明します。

### 1. インストール

まず、`nbstripout` をインストールします。ターミナルを開き、以下のコマンドを実行します。

```bash
pip install nbstripout
```

### 2. プロジェクトリポジトリへの設定

特定のプロジェクトに対して `nbstripout` を有効にします。設定したいプロジェクトのルートディレクトリで以下のコマンドを実行します。

```bash
nbstripout --install
```

これにより、プロジェクトの Git リポジトリにフィルターが設定され、コミット時にノートブックの出力が自動的に削除されます。

### 3. メタデータを無視する設定

プロジェクトごとにメタデータのトラッキングを無視するためには、プロジェクトの `.gitattributes` ファイルを設定します。このファイルをプロジェクトのルートディレクトリに作成し、以下の内容を追加します。

```bash
touch .gitattributes
open .gitattributes
```

```plaintext
*.ipynb filter=stripoutput
```

次に、フィルターを定義するためにプロジェクト内にフィルタースクリプトを追加します。プロジェクトのルートディレクトリに `filters/` ディレクトリを作成し、その中に `remove_metadata.py` ファイルを作成します。
```bash
mkdir filters
touch filters/remove_metadata.py
open filters/remove_metadata.py
```


#### `remove_metadata.py`
```python
import nbformat

def remove_metadata(notebook):
    for cell in notebook.cells:
        if 'metadata' in cell:
            cell['metadata'] = {}
    return notebook
```

#### `.gitattributes` の設定

`.gitattributes` ファイルに以下の内容を追加してフィルターを適用します。
```bash
open .gitattributes
```

```plaintext
*.ipynb filter=remove_metadata
```

次に、Git の設定ファイル `.git/config` に以下のフィルター定義を追加します。

#### `.git/config`
```bash
open .git/config
```


```plaintext
[filter "remove_metadata"]
    clean = "python filters/remove_metadata.py"
    smudge = cat
```

### 4. リポジトリの全 `.ipynb` ファイルに適用

既存の `.ipynb` ファイルにも設定を適用するには、以下のコマンドを実行します。

```bash
git add .
git commit -m "Apply nbstripout and metadata filter"
```

これにより、リポジトリ内のすべてのノートブックファイルに対してフィルターが適用されます。

### 5. ローカル設定の確認

設定が正しく適用されたことを確認するには、以下のコマンドを実行します。

```bash
git config --get filter.remove_metadata.clean
```

出力として以下のような内容が表示されれば、設定が正しく行われています。

```plaintext
python filters/remove_metadata.py
```

### 6. コミット前の確認

コミット前にノートブックの出力とメタデータが削除されたことを確認するには、以下のコマンドを使用して変更をステージングします。

```bash
git add <your-notebook>.ipynb
```

次に、以下のコマンドを実行してステージングされた変更内容を確認します。

```bash
git diff --cached
```

出力およびメタデータが削除されていることを確認できます。

### 7. 解除方法

設定を解除したい場合は、以下のコマンドを実行します。

```bash
nbstripout --uninstall
```

これにより、プロジェクトのリポジトリから `nbstripout` フィルターが削除されます。

### まとめ

`nbstripout` は Jupyter Notebook の出力およびメタデータを削除し、Git リポジトリの管理を簡素化する強力なツールです。特定のプロジェクトごとに設定を行うことで、必要に応じた柔軟な管理が可能になります。macOS M3 環境でのインストールと設定手順を守れば、ノートブックの管理がより効率的になります。