# プロジェクトのルートディレクトリを簡単に指定するPythonスクリプト

## このスクリプトが必要な理由

プロジェクトを進める中で、正しいディレクトリに素早く移動することは非常に重要です。特に、プロジェクト単位でコードやデータを整理する際に、例えば Jupyter Notebook フォルダから data フォルダを参照したい場合に、ベースのディレクトリを適切に指定する必要があります。しかし、`os.chdir('../')` のように手動でディレクトリを戻る方法を使用すると、複数回実行した際にパスがずれてしまう問題が生じがちです。

このスクリプトを使えば、指定したディレクトリを自動的に探し、適切に移動してくれるため、複雑なディレクトリ構造を持つプロジェクトでも効率的に作業を行うことができます。特に、プロジェクトのベースディレクトリを設定し直すことにより、Jupyter Notebook の実行時にコードの整合性を保つことができます。

## 目的
このスクリプトは、指定されたディレクトリ (`target_dir_name`) を探して作業ディレクトリを変更するものです。現在のディレクトリが指定されたディレクトリでない場合、上位ディレクトリを探索し、目標のディレクトリに移動します。

## 使用方法
- `target_directory` に目標ディレクトリ名を設定します。
- スクリプトはカレントディレクトリからその親ディレクトリを順に探索し、見つかった場合はそのディレクトリに移動します。
- **`notebooks` ファイルの一番最初に実行する形で使用することを想定しています。**これにより、プロジェクトのベースディレクトリを正しく設定し、その後のコードの実行をスムーズに行うことができます。

## 想定されているディレクトリ構成
以下のようなディレクトリ構造を想定しています。
```
project_root/
  ├── notebooks/
  │     └── analysis_notebook.ipynb
  ├── data/
  │     └── dataset.csv
  ├── code/
  │     └── analysis.py
  └── other_folders/
```
- `notebooks/` フォルダからスクリプトを実行し、`project_root` フォルダに移動したい場合などに使用します。
- このようにプロジェクト内で複数のフォルダを横断して作業を行う場合、各作業のベースとなるディレクトリを常に正しく設定することが重要です。

## 注意点
- 目標のディレクトリが見つからない場合、エラーメッセージを出力し、プログラムを終了します (`sys.exit(1)` を使用)。
- ディレクトリを変更した後、現在の作業ディレクトリを確認するための出力があります。

## コード
```python
from pathlib import Path
import sys
import os

def ensure_target_directory(target_dir_name: str):
    """
    現在の作業ディレクトリが target_dir_name でない場合、
    上位のディレクトリを探索して target_dir_name に移動します。
    """
    current_path = Path.cwd()
    print(f"現在のディレクトリ: {current_path}")

    # 目標ディレクトリが見つかるまでループ
    for parent in [current_path] + list(current_path.parents):
        if parent.name == target_dir_name:
            print(f"目標ディレクトリ '{target_dir_name}' が見つかりました: {parent}")
            os.chdir(parent)
            print(f"ディレクトリを '{parent}' に変更しました。")
            return
    # 見つからなかった場合
    print(f"エラー: '{target_dir_name}' ディレクトリが見つかりません。")
    sys.exit(1)

target_directory = 'project_root'
ensure_target_directory(target_directory)
print("現在のディレクトリ:", Path.cwd())
```