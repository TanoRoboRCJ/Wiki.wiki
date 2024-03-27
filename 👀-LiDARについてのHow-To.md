# 共分散についてのHow To

# やりたいこと

実測データによるヒストグラムdata_nと参照ヒストグラムref_nの共分散を求める。その共分散が一番デカくなるタイミングがいわゆる壁の波。

# 1. 平均を出す

$$
\begin{split}
\mu_{d}&=\frac{1}{n}\sum_{k=1}^n\mathit{data}_k\\
\end{split}
$$

$$
\begin{split}
\mu_{r}&=\frac{1}{n}\sum_{k=1}^n\mathit{ref}_k\\
\end{split}
$$

そりゃぁそう

# 2. 偏差積和を出す

$$
\begin{split}
S_{dr}=\sum_{k=1}^n(\mathit{data_k}-\mu_d)(\mathit{ref}_k-\mu_r)
\end{split}
$$

どうしよう！！どうしよう！！どうしよう！！どうしよう！！どうしよう！！朝ー！！！！！！

# 3. 共分散を出す

$$
\begin{split}
Cov.&=\frac{S_{dr}}{n}\\
&=\frac{1}{n}\sum_{k=1}^n(\mathit{data}_k-\mu_d)(\mathit{ref}_k-\mu_r)
\end{split}
$$

後は頑張って共分散がデカくなるタイミングを探そう！！！！！（ゴリ押し回数ゲー）

# 番外編

とここまで書いてきたけど、上記の式は使わない（え

チート技があるらしい

$$
\begin{split}
Cov.&=E[\mathit{data},\mathit{ref} \, ]-\mu_d\mu_r\\
&=\frac{1}{n}\sum_{k=1}^n \mathit{data}_n\mathit{ref}_n -\mu_d\mu_r\\
\end{split}
$$

こっちの方が計算量少なくていいね！！！！（µdµrは使いまわせる、0中心で波打つ正弦波をrefにすればµdµrは0と見なせる）

なので、こう。

$$
\begin{split}
Cov.&=E[\mathit{data},\mathit{ref} \, ]-\mu_d\mu_r\\
&=\frac{1}{n}\sum_{k=1}^n \mathit{data}_n\mathit{ref}_n
\end{split}
$$

もう簡単だね！！for文でゴリ回して出来上がり！！