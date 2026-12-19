# Self-Attention（自己注意機構）

!!! note "サンプル"
    手書き原本の文字起こしではありません。

## 基本概念

文中の各トークンが他のトークンからどの情報を受け取るかを計算し、文脈に応じた表現を得る仕組みです。

| 記号 | 英語・日本語 | 役割 |
|---|---|---|
| $Q$ | Query（クエリ） | どの情報を探すか |
| $K$ | Key（キー） | 何に関連するか |
| $V$ | Value（バリュー） | 集約する情報 |

## 数式

$$
\operatorname{Attention}(Q,K,V)
= \operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

例えば、あるトークンの注意重みが $[0.8, 0.2]$ で、二つの Value が以下の場合、

$$
V=\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}
$$

出力は $[0.8,0.2]V=[1.6,0.6]$ になります。重みだけでなく、各トークンが持つ情報ベクトルを混ぜるのがポイントです。

## Python

~~~python
import numpy as np

Q = np.array([[1., 0.]])
K = np.array([[1., 0.], [0., 1.]])
V = np.array([[2., 0.], [0., 3.]])

scores = Q @ K.T / np.sqrt(K.shape[-1])
exp = np.exp(scores - scores.max(axis=-1, keepdims=True))
weights = exp / exp.sum(axis=-1, keepdims=True)
output = weights @ V
print(output)
~~~

このコードは一つの Query に対する計算例です。上の手計算とは異なる重みを使用します。
