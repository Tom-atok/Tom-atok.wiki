# Seabornを用いた統計量の可視化チートシート

Seabornを用いた基本的な統計量の可視化を行うためのチートシートを作成することで、データ分析の効率を高めることができます。以下に代表的な統計量の図示を行うためのコード例をまとめました。

### 1. 基本的なインポートと設定
まず、Seabornを使う際の基本的なインポートと設定です。
```python
import seaborn as sns
import matplotlib.pyplot as plt

# テーマの設定
sns.set_theme(style="whitegrid")
```

### 2. ヒストグラム
データの分布を視覚化するためのヒストグラムです。
```python
# ヒストグラムの描画
sns.histplot(data=df, x="column_name", bins=30, kde=True)
plt.show()
```
- `bins`はビンの数を指定します。
- `kde=True`でカーネル密度推定を追加できます。

### 3. ボックスプロット
データの中央値や四分位範囲を視覚化するためのボックスプロットです。
```python
# ボックスプロットの描画
sns.boxplot(data=df, x="category_column", y="value_column")
plt.show()
```
- カテゴリごとのデータの分布を比較するのに便利です。

### 4. バイオリンプロット
ボックスプロットに加えてデータの分布形状も示すバイオリンプロットです。
```python
# バイオリンプロットの描画
sns.violinplot(data=df, x="category_column", y="value_column", inner="quartile")
plt.show()
```
- `inner="quartile"`で四分位数を表示できます。

### 5. ペアプロット
複数の変数間の関係を視覚化するためのペアプロットです。
```python
# ペアプロットの描画
sns.pairplot(df, hue="category_column")
plt.show()
```
- `hue`でカテゴリごとに色分けできます。

### 6. 散布図と回帰直線
2つの変数間の関係を示す散布図と回帰直線の描画です。
```python
# 散布図と回帰直線の描画
sns.lmplot(data=df, x="x_column", y="y_column", hue="category_column")
plt.show()
```
- `hue`を指定すると、カテゴリごとに色分けされます。

### 7. ヒートマップ
相関行列などを視覚化するためのヒートマップです。
```python
# 相関行列の計算とヒートマップの描画
corr = df.corr()
sns.heatmap(corr, annot=True, cmap="coolwarm")
plt.show()
```
- `annot=True`で各セルに相関係数を表示します。

### 8. カウントプロット
カテゴリ変数のカウントを視覚化するカウントプロットです。
```python
# カウントプロットの描画
sns.countplot(data=df, x="category_column")
plt.show()
```
- 各カテゴリの出現頻度を示します。

### まとめ
これらのコード例を使うことで、Seabornを用いた基本的な統計量の可視化が簡単に行えます。必要に応じてパラメータを調整し、データの特徴を効果的に伝える視覚化を行いましょう。
