# 確率変数と期待値

!!! note "サンプル"
    手書き原本の文字起こしではありません。

## 期待値（Expected Value）

離散型確率変数 $X$ の期待値は、取り得る値をその確率で重み付けした平均です。

$$
E[X]=\sum_x xP(X=x)
$$

例えば、公平なサイコロを投げる場合、期待値は $3.5$ です。

~~~python
values = range(1, 7)
expected_value = sum(x / 6 for x in values)
print(expected_value)  # 3.5
~~~

## 分散（Variance）

$$
\operatorname{Var}(X)=E[(X-E[X])^2]
$$

期待値を中心とするばらつきの尺度です。
