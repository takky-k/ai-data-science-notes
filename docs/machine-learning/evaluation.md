# 学習と評価

!!! note "サンプル"
    手書き原本の文字起こしではありません。

## データの分割

| データ | 目的 |
|---|---|
| Training set（訓練データ） | パラメータを学習 |
| Validation set（検証データ） | モデル選択・設定調整 |
| Test set（テストデータ） | 最終性能の評価 |

## 正解率（Accuracy）

$$
\text{Accuracy}=\frac{\text{正しく分類した件数}}{\text{全件数}}
$$

~~~python
y_true = [0, 1, 1, 0]
y_pred = [0, 1, 0, 0]
accuracy = sum(a == b for a, b in zip(y_true, y_pred)) / len(y_true)
print(accuracy)  # 0.75
~~~

クラスの不均衡が大きい場合には、正解率だけでなく適合率（Precision）、再現率（Recall）なども検討します。
