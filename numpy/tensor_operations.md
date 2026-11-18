# テンソルの基本操作

## 要素ごとの演算

```python
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6], [7, 8]])

print("加算:\n", a + b)
print("減算:\n", a - b)
print("要素積:\n", a * b)
```

実行結果:

```
加算:
 [[ 6  8]
 [10 12]]
減算:
 [[-4 -4]
 [-4 -4]]
要素積:
 [[ 5 12]
 [21 32]]
```

## 行列積 (ドット積)

```python
print("行列積:\n", np.dot(a, b))
```

実行結果:

```
行列積:
 [[19 22]
 [43 50]]
```

要素積 (`a * b`) は同じ位置の要素をそのまま掛けるだけですが、行列積 (`np.dot(a, b)`) は行と列の内積を計算するため、結果が異なります。

## 転置 (transpose)

```python
a = np.array([[1, 2, 3], [4, 5, 6]])
print("元の配列 (shape", a.shape, "):\n", a)
print("transpose:\n", a.T)
```

実行結果:

```
元の配列 (shape (2, 3) ):
 [[1 2 3]
 [4 5 6]]
transpose:
 [[1 4]
 [2 5]
 [3 6]]
```

行と列を入れ替える操作で、`shape (2, 3)` が `(3, 2)` になります。

## 形状変換 (reshape)

```python
r = a.reshape(3, 2)
print("reshape(3, 2):\n", r)
```

実行結果:

```
reshape(3, 2):
 [[1 2]
 [3 4]
 [5 6]]
```

transposeとは異なり、reshapeは要素の並び順(メモリ上の並び)はそのまま、形状だけを変更します。
