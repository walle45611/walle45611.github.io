---
id: roformer2021
type: manuscript
title: "RoFormer: Enhanced Transformer with Rotary Position Embedding"
issued:
  date-parts:
    - - 2021
URL: https://arxiv.org/abs/2104.09864
language: en
author:
  - family: Su
    given: Jianlin
  - family: Lu
    given: Yu
  - family: Pan
    given: Shengfeng
  - family: Murtadha
    given: Ahmed
  - family: Wen
    given: Bo
  - family: Liu
    given: Yunfeng
year: "2021"
dateCreated: 2026-10-08
reading-status: to-read
aliases:
  - "RoFormer: Enhanced Transformer with Rotary Position Embedding"
  - RoFormer - Enhanced Transformer with Rotary Position Embedding
tags:
  - literature_note
attachment:
  - "[[raw/my-vault/Assets/Note/Research/Papers/RoFormer - Enhanced Transformer with Rotary Position Embedding.pdf|PDF]]"
blog: true
blog_title: 從線性代數理解 RoPE 的旋轉矩陣與直和
blog_date: 2026-12-04
blog_url: https://blog.walle4561.com/articles/posts/rope-rotation-direct-sum/
blog_topic:
blog_tag:
---
# RoFormer: Enhanced Transformer with Rotary Position Embedding

## 為什麼 attention 需要相對位置？

假設一個 attention head 要根據前一個 token 判斷當前 token 的意思。「前一個」可能是位置 10 對位置 9，也可能是位置 80 對位置 79。兩者的絕對位置不同，但這個 head 想辨認的是同一件事：key 在 query 前面一步。

RoPE（Rotary Position Embedding）讓這兩組位置在打分時使用同一個旋轉 $R_1$。若 query、key 的內容向量分別為 $q,k$，兩組都算 $qR_1k^\top$；若 key 改在前面兩步，則算 $qR_2k^\top$。**這樣的好處是，一個 head 可以在序列的不同地方重複使用它學到的相對位置規律。** 模型仍能依內容給出不同分數，因為 $q$ 和 $k$ 是從內容投影出來的。[RoFormer，§3.2](https://arxiv.org/abs/2104.09864)

**用兩個 token 比較兩種做法。** 假設詞 A 查詢前一個詞 B，兩者的內容向量都是 $(1,0)$，並取 $W_Q=W_K=I_2$，先看 query 和 key 的內積 $qk^\top$。標準 attention 接著會把內積除以 $\sqrt{d_k}$，其中 $d_k$ 是 key 的維度，最後才用 softmax 算出權重。這個例子是二維，所以下表列的是除以 $\sqrt{2}$ 之前的數字。把同一對詞從位置 $(1,0)$ 平移到 $(2,1)$，兩次都是「往前看一步」。

在 *Attention Is All You Need* 的第一對正弦、餘弦座標中，$PE_p=(\sin p,\cos p)$，角度以弧度計。把位置加進詞向量後，位置 0、1、2 的表示依序約為 $(1,1)$、$(1.8415,0.5403)$、$(1.9093,-0.4161)$。

以位置 1 的 A 為例，詞向量是 $(1,0)$，位置編碼是 $(\sin 1,\cos 1)\approx(0.8415,0.5403)$。兩者逐項相加：
$$
(1,0)+(\sin 1,\cos 1)\approx(1+0.8415,\;0+0.5403)=(1.8415,\;0.5403).
$$
位置 0 的 B 則是 $(1,0)+(\sin 0,\cos 0)=(1,0)+(0,1)=(1,1)$。因此下面內積的第一項是 A 的第一個分量 $1.8415$ 乘上 B 的第一個分量 $1$。

RoPE 也取每步 1 弧度，但它會旋轉 $(1,0)$，三個位置的表示依序為 $(1,0)$、$(\cos1,\sin1)$、$(\cos2,\sin2)$。

| 內積（還沒有除以 $\sqrt{d_k}$）   | A 在 1、B 在 0                            | A 在 2、B 在 1                                    |
| ------------------- | -------------------------------------- | ---------------------------------------------- |
| 原始 Transformer：先加位置 | $1.8415\times 1+0.5403\times 1\approx2.382$      | $1.9093\times 1.8415-0.4161\times 0.5403\approx3.291$    |
| RoPE：旋轉 query 和 key | $\cos1\cdot1+\sin1\cdot0\approx0.5403$ | $\cos2\cos1+\sin2\sin1=\cos(2-1)\approx0.5403$ |

橫著看同一列：固定詞的內容、兩者一起移動，原始 Transformer 的加法仍會改變這組內積。RoPE 的兩個角度相減後都剩 1 弧度，因此同一個「前一步」在兩處給出相同分數。

那麼，原始 Transformer 已經有正弦、餘弦位置編碼，為什麼還要旋轉？兩種做法的差異，要看位置資訊經過 query 和 key 的投影後，究竟以什麼形式進入內積。

## 原始 Transformer 怎麼把位置放進 attention？

在 2017 年的 *Attention Is All You Need* 裡，Transformer 把位置 $p$ 編成一個和詞嵌入同維度的向量 $PE_p$。每一對座標使用同一個頻率 $\omega_i=10000^{-2i/d}$，分別填入 $\sin(p\omega_i)$ 和 $\cos(p\omega_i)$，其中 $d$ 是嵌入維度。模型把它加到輸入：$h_p=x_p+PE_p$，其中 $x_p$ 表示縮放後的詞嵌入。[原論文 §3.5](https://arxiv.org/html/1706.03762#S3.SS5)

用行向量記 $p_i=PE_i$、$\tilde x_i=x_i+p_i$。第一層 self-attention 的一個 head 先算 $q_i=\tilde x_iW_Q$、$k_j=\tilde x_jW_K$。令 $W=W_QW_K^\top$，縮放前的內積可展開成四項：

$$
q_i k_j^\top=(x_i+p_i)W(x_j+p_j)^\top
=\underbrace{x_iWx_j^\top}_{內容與內容}
+\underbrace{x_iWp_j^\top}_{內容與位置}
+\underbrace{p_iWx_j^\top}_{位置與內容}
+\underbrace{p_iWp_j^\top}_{位置與位置}.
$$

單一頻率的正弦、餘弦位置向量本身就滿足 $p_i p_j^\top=\cos((i-j)\omega)$。完整 attention 還包含投影與上式的交叉項。[原論文 §3.2.1](https://arxiv.org/html/1706.03762#S3.SS2.SSS1)

中間兩項各自用到一端的位置。因此即使固定內容、把兩個位置一起平移，完整分數也未必相同。2021 年的 RoFormer 把位置放到另一個步驟：先從內容投影出 query 和 key，再依各自的位置旋轉。這樣一來，兩個位置的作用會在內積裡合成一次旋轉。[RoFormer 原論文](https://arxiv.org/abs/2104.09864)

## 完整範例：兩個 token 從位置旋轉到 attention 輸出

兩列分別代表位置 0、1，$d_k=4$，每個 token 只能看自己和前面的 token：

$$
Q=\begin{pmatrix}1&2&3&4\\2&1&4&3\end{pmatrix},\quad
K=\begin{pmatrix}1&0&1&0\\0&1&0&1\end{pmatrix},\quad
V=\begin{pmatrix}1&2&0&1\\3&4&1&0\end{pmatrix}.
$$

### 每往後一個位置，要轉多少度？

以下沿用行向量，讓旋轉矩陣乘在右邊。先看一對座標，每前進一個 token 就轉 $\theta$。選擇行向量右乘後逆時針旋轉的矩陣：

$$
B(\alpha)=\begin{pmatrix}\cos\alpha&\sin\alpha\\-\sin\alpha&\cos\alpha\end{pmatrix},\qquad R_i=B(i\theta).
$$

### 四維的區塊對角矩陣如何作用？

![[Assets/Note/Research/RoFormer/rope-block-diagonal.png|RoFormer 論文中的旋轉矩陣，每對座標對應一個二維區塊]]

上圖擷取自 [RoFormer 原論文](https://arxiv.org/abs/2104.09864)。沿著主對角線讀，每個區塊只混合一對座標。用本文的行向量記法，令 $q=q_1\oplus q_2$，其中 $q_1=(a,b)$、$q_2=(c,d)$。取兩個平面的旋轉區塊 $A=B(p\theta_1)$、$C=B(p\theta_2)$，則

$$
(q_1\oplus q_2)(A\oplus C)
=(q_1,q_2)\begin{pmatrix}A&0\\0&C\end{pmatrix}
=(q_1A)\oplus(q_2C).
$$

右側的 $\oplus$ 是把兩個旋轉後的二維結果接回四維。每個平面可以用不同頻率；每一塊都滿足和角公式，因此整個區塊對角矩陣也滿足 $R_iR_j^\top=R_{i-j}$。

**第一步，逐列旋轉 $Q$ 和 $K$。** 位置 0 用 $R_0=I_4$，所以 $\hat q_0=(1,2,3,4)$、$\hat k_0=(1,0,1,0)$。位置 1 用 $R_1=B(90^\circ)\oplus B(30^\circ)$。兩個旋轉區塊分別為

$$
B(90^\circ)=\begin{pmatrix}0&1\\-1&0\end{pmatrix},\qquad
B(30^\circ)=\begin{pmatrix}\frac{\sqrt3}{2}&\frac12\\-\frac12&\frac{\sqrt3}{2}\end{pmatrix}.
$$

$$
\begin{aligned}
\hat q_1
&=(2,1)B(90^\circ)\oplus(4,3)B(30^\circ)\\
&=\left(-1,2,\;2\sqrt3-\frac32,\;2+\frac{3\sqrt3}{2}\right),\\
\hat k_1
&=(0,1)B(90^\circ)\oplus(0,1)B(30^\circ)\\
&=\left(-1,0,-\frac12,\frac{\sqrt3}{2}\right).
\end{aligned}
$$

因此 $\hat q_1\approx(-1,2,1.9641,4.5981)$。$V$ 直接用於最後的加權平均。

將同一個 $\hat q_1$ 寫成完整矩陣乘法，就能對照兩種算法：

$$
(2,1,4,3)
\begin{pmatrix}0&1&0&0\\-1&0&0&0\\0&0&\frac{\sqrt3}{2}&\frac12\\0&0&-\frac12&\frac{\sqrt3}{2}\end{pmatrix}
=\left(-1,2,2\sqrt3-\frac32,2+\frac{3\sqrt3}{2}\right).
$$

旋轉前 $\|q_1\|^2=2^2+1^2+4^2+3^2=30$。旋轉後，兩個區塊的長度平方分別為
$$
(-1)^2+2^2=5,\qquad
\left(2\sqrt3-\frac32\right)^2+\left(2+\frac{3\sqrt3}{2}\right)^2=12+\frac94+4+\frac{27}{4}=25.
$$
合計仍是 $30$。因此下面若看到內積改變，可以從向量夾角的變化來理解。

**每個向量需要幾次乘法？**

只算把一個向量旋轉一次所需的純量乘法，假設正弦、餘弦已備好，採一般矩陣乘法，不對特殊角度化簡。

| 做法 | $d_k=4$ | 一般偶數維度 $d_k$ |
|---|---:|---:|
| 按稠密矩陣逐項計算 | $4\times4=16$ | $d_k^2$ |
| 逐對套用二維旋轉 | $2\times2+2\times2=8$ | $(d_k/2)\times4=2d_k$ |

所以每個 query 或 key 的**位置旋轉**從 $O(d_k^2)$ 降到 $O(d_k)$。兩者都轉時，四維範例共需 16 次乘法。這項節省來自原本就選用區塊對角的旋轉；一般會混合四個座標的稠密旋轉仍要考慮跨平面的項。後續 attention 仍須計算可見 token 之間的分數。

**第二步，算出每個 query 和每個 key 的內積。** 先算沒有旋轉的情況：

$$
QK^\top=
\begin{pmatrix}
1+3&2+4\\2+4&1+3
\end{pmatrix}
=\begin{pmatrix}4&6\\6&4\end{pmatrix}.
$$

加入 RoPE 後，四個內積為

$$
\begin{aligned}
\hat q_0\hat k_0^\top&=1+3=4,\\
\hat q_0\hat k_1^\top&=-1-\frac32+4\cdot\frac{\sqrt3}{2}=2\sqrt3-5/2,\\
\hat q_1\hat k_0^\top&=-1+\left(2\sqrt3-\frac32\right)=2\sqrt3-5/2,\\
\hat q_1\hat k_1^\top&=1-\frac12\left(2\sqrt3-\frac32\right)+\frac{\sqrt3}{2}\left(2+\frac{3\sqrt3}{2}\right)=1+\frac34+\frac94=4.
\end{aligned}
$$

### 群同態如何把位置差寫進內積？

**從線性代數看，固定位置 $i$，改變的是向量。** 旋轉 $T_i(q)=qR_i$ 滿足線性（linearity）：$(au+bv)R_i=a(uR_i)+b(vR_i)$。也就是說，先把兩個向量各自旋轉，再取線性組合，會得到相同的結果。

**從抽象代數看，改變的是位置 $i$，觀察的是對應的旋轉如何合成。** 位置用加法組合，旋轉用矩陣乘法組合。由三角函數的和角公式，$B(\alpha)B(\beta)=B(\alpha+\beta)$。因此映射 $\rho:(\mathbb Z,+)\to SO(2)$、$\rho(i)=R_i$ 滿足 $R_iR_j=R_{i+j}$。這就是**群同態**：先走 $i$ 步再走 $j$ 步，和直接走 $i+j$ 步得到同一個矩陣。

零步對應 $R_0=I$，倒退 $j$ 步對應 $R_{-j}=R_j^{-1}$。旋轉矩陣又是正交矩陣，所以 $R_j^{-1}=R_j^\top$。把這兩個性質接起來：

$$
\boxed{R_iR_j^\top=R_iR_{-j}=R_{i-j}}.
$$

令 $q,k$ 為投影後的內容向量。位置 $i$ 的 query 與位置 $j$ 的 key 的內積為
$$
(qR_i)(kR_j)^\top=qR_iR_j^\top k^\top=qR_{i-j}k^\top.
$$

所以 RoPE 把「同時平移兩端，位置差不變」直接寫進打分公式。模型仍要學 $W_Q,W_K$，才能根據內容判斷哪些相對位置值得關注。原論文以欄向量寫作 $q^\top R_i^\top R_j k$，中間得到 $R_{j-i}$；這裡把旋轉矩陣轉置後用行向量右乘，兩種寫法給出的純量相同。

**用剛算過的第二列第一欄驗算。** 固定 $q_1=(2,1,4,3)$ 與 $k_0=(1,0,1,0)$ 的內容，將它們從位置 $(1,0)$ 同時移到 $(2,1)$。此時 query 的兩對座標分別轉 $180^\circ$、$60^\circ$，key 則轉 $90^\circ$、$30^\circ$：

$$
\begin{aligned}
q_1R_2&=(-2,-1,\;2-3\sqrt3/2,\;2\sqrt3+3/2),\\
k_0R_1&=(0,1,\;\sqrt3/2,\;1/2),\\
(q_1R_2)(k_0R_1)^\top
&=-1+(2-3\sqrt3/2)\sqrt3/2+(2\sqrt3+3/2)/2\\
&=2\sqrt3-5/2\approx0.9641.
\end{aligned}
$$

這正是原本 $\hat q_1\hat k_0^\top$ 的分數。位置差 $2-1=1-0=1$，所以兩次都等於 $q_1R_1k_0^\top$。回到原本的位置 0、1，把這個分數放進 softmax。

**第三步，縮放、加 causal mask，再逐列算 softmax。** 記 $h=2\sqrt3-5/2\approx0.9641$。除以 $\sqrt{d_k}=2$ 後，位置 0 看不到位置 1，因此右上角加上 $-\infty$：

$$
L=\begin{pmatrix}2&-\infty\\3&2\end{pmatrix},\qquad
L_{\rm RoPE}=\begin{pmatrix}2&-\infty\\h/2&2\end{pmatrix}.
$$

兩者第一列的權重都是 $(e^2,0)/e^2=(1,0)$。第二列對位置 0 的權重分別為

$$
a=\frac{e^3}{e^3+e^2}\approx0.731059,\qquad
b=\frac{e^{h/2}}{e^{h/2}+e^2}\approx0.179764.
$$

第二列對位置 1 的權重是剩下的 $1-a$ 或 $1-b$。因此

$$
A=\begin{pmatrix}1&0\\a&1-a\end{pmatrix},\qquad
A_{\rm RoPE}=\begin{pmatrix}1&0\\b&1-b\end{pmatrix}.
$$

**第四步，將權重乘上 $V$。** 第一列直接得到 $1v_0+0v_1=(1,2,0,1)$。第二列設第一個權重為 $w$，把四個輸出分量都展開：

$$
\begin{aligned}
wv_0+(1-w)v_1
&=w(1,2,0,1)+(1-w)(3,4,1,0)\\
&=(w+3(1-w),\;2w+4(1-w),\;1-w,\;w)\\
&=(3-2w,\;4-2w,\;1-w,\;w).
\end{aligned}
$$

分別代入 $w=a$ 和 $w=b$，得到完整輸出：

$$
AV\approx\begin{pmatrix}1&2&0&1\\1.5379&2.5379&0.2689&0.7311\end{pmatrix},
\qquad
A_{\rm RoPE}V\approx\begin{pmatrix}1&2&0&1\\2.6405&3.6405&0.8202&0.1798\end{pmatrix}.
$$

在這個例子裡，位置 1 對自己的未縮放分數維持在 4，對位置 0 的分數從 6 降到約 0.9641。因為 softmax 比較同一列的分數，即使自己的分數沒變，只要另一個位置的分數降低，分給自己的權重就會從約 0.2689 升到 0.8202。

這會改變位置 1 從兩個 token 各取多少資訊。看輸出的第三個分量最清楚：$v_0$ 在這裡是 0，$v_1$ 是 1，所以加權後的數值恰好等於分給自己的權重，從 $0.2689$ 變成 $0.8202$。RoPE 透過相對位置改變 query 和 key 的對齊程度，進而改變兩個 value 混合的比例。這次是自己的占比提高；換一組 query 和 key，也可能是前一個 token 的占比提高。

## 相隔越遠，旋轉如何影響內積的上界？

![[Assets/Note/Research/RoFormer/distance.png|圖 2：相對距離與位置相關的上界因子]]

圖 2 的橫軸是兩個 token 相隔的步數，縱軸是內積上界中由位置決定的因子。距離增加時，各二維區塊以不同速度旋轉，對應的方向會部分抵消。在圖示範圍內，曲線整體往下，中間也有回升。單一 query 實際分給哪個 key 較多權重，還要看內容向量與其他可見 key 的分數。[RoFormer §3.4.3，圖 2](https://arxiv.org/pdf/2104.09864#page=8)

## RoFormer 的實驗結果

### 預訓練：相同步數下，loss 有什麼差別？

![[Assets/Note/Research/RoFormer/loss.png|圖 3：RoFormer 與 BERT 的 MLM loss，以及 Performer 有無 RoPE 的 LM loss]]

橫軸以千次訓練步數為單位。左圖比較 RoFormer 與 BERT 的遮罩語言模型損失（MLM loss）；右圖比較 Performer 加入與未加入 RoPE 的語言模型損失（LM loss）。兩張圖中，藍線在大部分相同步數下都低於橘線。這表示在這兩組設定中，使用 RoPE 的模型能用較少步數達到相近的訓練損失。[原論文圖 3](https://arxiv.org/pdf/2104.09864#page=10)

### 翻譯與語言理解：下游任務有多少改善？

![[Assets/Note/Research/RoFormer/bleu.png|表 1：WMT 2014 英翻德的 BLEU]]

在 WMT 2014 英翻德測試集上，Transformer-base 為 **27.3 BLEU**，RoFormer 為 **27.5 BLEU**，增加 **0.2 BLEU**。[原論文表 1](https://arxiv.org/pdf/2104.09864#page=9)

![[Assets/Note/Research/RoFormer/glue.png|表 2：BERT 與 RoFormer 在六項 GLUE 任務的比較]]

GLUE 的結果依任務而異。RoFormer 在 MRPC、STS-B、QQP 較高，其中 QQP 的 F1 從 **71.2 升至 86.4**；在 SST-2、QNLI、MNLI 較低，例如 QNLI 的準確率從 **90.5 降至 88.0**。這也說明為什麼要把預訓練 loss 和下游指標分開看。[原論文表 2](https://arxiv.org/pdf/2104.09864#page=10)

### 中文法律案例比對：保留更長的輸入有幫助嗎？

![[Assets/Note/Research/RoFormer/cail.png|表 5：CAIL2019-SCM 的驗證集與測試集準確率]]

在 CAIL2019-SCM，先固定最大輸入長度為 512，BERT、WoBERT、RoFormer 的測試準確率分別為 **67.77%、68.10%、68.29%**。再看 RoFormer 自身，把最大長度從 512 提高到 1024，驗證準確率從 **64.13% 升至 66.07%**，測試準確率從 **68.29% 升至 69.79%**（增加 **1.50 個百分點**）。第二個比較同時改變了可讀取的文本長度，因此這 1.50 個百分點衡量的是兩種長度設定的差異。[原論文表 5](https://arxiv.org/pdf/2104.09864#page=12)

## 訓練好的模型真的會用這些旋轉嗎？

### 為什麼每個區塊的轉速不同？

轉速是 RoFormer 規定好的。第 $i$ 個二維區塊每往後一個 token 轉 $\theta_i=10000^{-2(i-1)/d}$，$i=1,\dots,d/2$，其中 $d$ 是向量維度。這組數字沿用原始 Transformer 正弦位置編碼的頻率。[RoFormer §3.2.2](https://arxiv.org/abs/2104.09864)

以常見的 $d=128$ 為例：

| 區塊 | 每個 token 轉多少 | 轉完一圈要幾個 token |
| --- | --- | --- |
| 第 1 個（最快） | 1 弧度（約 57°） | 約 6 個 |
| 第 64 個（最慢） | 約 0.0001 弧度 | 約 54,000 個 |

可以把它想成時鐘的指針。秒針轉得快，差 1 秒就看得出來，但一分鐘就轉回原點；時針轉得慢，差 1 秒看不出來，卻能表示好幾個小時。只用一種轉速會顧此失彼：只有快的，遠的距離會因為繞圈而搞混；只有慢的，近的距離分不出來。從快到慢排一整排，近的和遠的位置關係才都表示得出來。

### 用 `ABCDEFG` 看快慢的差別

把位置編成 A=0、B=1、…、G=6，由 G 當 query 去看前面每個字母。為了只看位置的效果，假設所有字母在這個區塊的內容向量都是 $(1,0)$，分數就只剩 $\cos(\text{距離}\times\theta)$。

| key | 距離 G | 快的區塊（$\theta=1$） | 慢的區塊（$\theta\approx0.0001$） |
| --- | ---- | ---------------- | --------------------------- |
| G   | 0    | 1.00             | 1.000                       |
| F   | 1    | 0.54             | 1.000                       |
| E   | 2    | −0.42            | 1.000                       |
| D   | 3    | −0.99            | 1.000                       |
| C   | 4    | −0.65            | 1.000                       |
| B   | 5    | 0.28             | 1.000                       |
| A   | 6    | **0.96**         | 1.000                       |

- **快的區塊**：照「附近的詞通常比較相關，越遠越不相關」的想法，A 離 G 最遠，分數應該最低。但在這個區塊，A 的分數是 0.96，反而比緊鄰的 F（0.54）還高，因為轉 6 弧度約是 344°，幾乎轉回原點。分數跟著繞圈上上下下，不會一路變小；但相鄰距離的分數差很多，適合精確分辨「前一個」和「前兩個」。
- **慢的區塊**：七個位置的分數都約是 1，位置幾乎沒有造成差別。分數高低只看內容：如果 G 要找的意思在 C，C 隔了 4 個字也能拿到最高分。

實際模型有很多區塊，最後的分數是所有區塊加總，這裡只拆出一個來看。

### Gemma 7B 實際怎麼用這些區塊？

**原本的解釋（RoFormer）：** RoPE 有用，是因為距離越遠 attention 越小，模型自然比較注意附近的詞；背後的假設是附近的詞通常比較相關。

**[*Round and Round We Go!*](https://arxiv.org/abs/2410.06205) 的觀點：** 作者去看 Gemma 7B 實際怎麼用 RoPE，發現不是這樣：

1. 旋轉會繞圈，遠的詞照樣可以拿高分，「越遠越小」並不成立。
2. 模型真正利用的是不同轉速的分工：
    - 快的區塊讓模型能精確抓位置，例如「看前一個詞」。完全沒有位置編碼的模型很難做到這種精確的位置 attention。
    - 慢的區塊幾乎不受位置影響，讓模型能專心比對意思。

所以 RoPE 有用，不是因為它讓遠處的 attention 變小，而是因為它同時給了模型「抓位置」和「比對意思」兩種工具：快的區塊負責抓位置，慢的區塊負責比對意思。

**這個發現的實際用途：** 最慢的區塊在一般長度下幾乎不轉，但文章一長，它還是會慢慢轉，比對意思時就會受到位置干擾。作者因此提出 p-RoPE：把最慢的那些區塊直接拿掉旋轉，讓它們完全只管意思。根據論文的實驗，這樣做效果比原本的 RoPE 好。
