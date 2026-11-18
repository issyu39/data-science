# ベクトル化とは

ベクトル化とは、forループを使わずに配列全体へ一括で演算を適用することです。NumPyは内部でC言語レベルの最適化されたループを使うため、Pythonのforループより大幅に高速になります。

## ループ vs ベクトル化

```python
import numpy as np

a = list(range(10))
arr = np.arange(10)

# forループ
result_loop = [x * 2 for x in a]
print("ループ:", result_loop)

# ベクトル化
result_vec = arr * 2
print("ベクトル化:", result_vec)
```

実行結果:

```
ループ: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
ベクトル化: [ 0  2  4  6  8 10 12 14 16 18]
```
