# 第一章
### 条件概率
- P(A|B)=$\frac{P(AB)}{P(B)}$
- P（A1A2……An）=P(A1)P(A2|A1)P(A3|A1A2)… P(An|A1A2…An)
- P(A)P(B|A)=P(B)P(A|B)=P(AB)
#### 完备事件组
定义: 若n 个事件Al，A2 ...,An 满足
1. Al，A2 ..., An 两两互不相容;
2. Al U A2 U … UAn = P 。
则称Al,A2,..., An 为样本空间P的一个划分或完备事件组。
设Al,A2,... , An 为完备事件组，则对事件B 有
$$ P(B)=\sum_{k=1}^{n}P(A_{k})P(B|A_{k}) $$
#### 贝叶斯公式
若A1,A2……An是完备事件组，则对事件B有
$$ P(A_{i}|B)=\frac{P(A_{i})P(B|A_{i})}{\sum_{k=1}^{n}P(A_{k})P(B|A_{k})} $$
### 独立性
事件A，B独立：P(AB)=P(A)P(B),P(A|B)=P(A),P(B|A)=P(B).
- n个事件$A_1,A_2......A_n$独立的条件为对于任意的$2<=i<=n,1<=a_1<=a2...<=an<=n,有P(A_{a1}A_{a2}......A_{ai})=P(A_{a1})P(A_{a2})......P(A_{ai})$
- 若n个事件是相互独立的，随机分为没有公共事件的k个组，则这k个组组内做事件运算得到的k个事件也是相互独立的。
- 小概率事件原理:设$A_{i}=p$为第i次A发生的概率，则n$\to \infty$次事件A都不发生的概率为$$P(\overline{A_{1}}.\overline{A_2}.....\overline{A_n})=(1-p)^{n}\to0$$A至少发生一次的概率为1
### 独立重复实验概型
- 泊松定理：设n为正整数，$\lambda=np_n$为常数，则对任意正整数k有$$\lim_{n\to \infty}{C^k_np^k_n(1-p_n)^{n-k}}=\frac{\lambda^k}{k!}e^{-\lambda}$$
# 第二章
### 分布函数
规定**分布函数F(x)=P(X<=x)**，有如下性质
- $\forall x_2 > x_1有F(x_2)>F(x_1)$
- 0<=F(x)<=1 $F(-\infty)=0,F(+\infty)=1$
- F(x)右连续
### 离散型随机变量
$F(x)=P(X<=x)=\sum_{i}^{n(x)}k_i$
#### 0-1分布
X={0,1}
#### 二项分布(B(n,p))
$$p_k=P(X=k)=\binom{k}{n}p^{k}q^{n-k}$$
- k=$k_0$时取到最大值,则有$(n+1)p-1<=k_0<=(n+1)p$
#### 泊松分布
$$p_k=P(X=k)=\frac{\lambda^k}{k!}e^{-\lambda}$$称**X符合参数为的$\lambda$泊松分布**,记为X~$P(\lambda)$,
- 该分布有性质:$\sum_{k=0}^{\infty}p_k=e^{-\lambda}\sum_{k=0}^{\infty}\frac{\lambda^k}{k!}=e^{-\lambda}e^{\lambda}=1$
- k取小于$\lambda$的最大整数时，pk最大
- $\lambda>0$
#### 几何分布
$$p_k=P(X=k)=p^{k-1}q$$

- 有性质:$\sum_{k=1}^{\infty}p_k=p\sum_{k=1}^{\infty}p^{k-1}=p\frac{1}{1-q}=1$
- 具有无记忆性
### 连续型随机变量
#### 密度函数
$F(x)=\int_{-\infty}^{x}f(n)dn$
f(n)称为**密度函数**(分布律)
- 密度函数的充要条件:1.非负性，2.归一性$\int_{-\infty}^{+\infty}f(x)=1$
- F(x)连续
- 若f(x)在t点连续，则F(x)在t点可导
#### 几个常用的连续型分布
##### 均匀分布(U)
$p(x)=\begin{cases}\frac{1}{b-a}&a<x<b\\ 0&其他\end{cases}$
$F(x)=\begin{cases}0&x<a\\ \frac{x-a}{b-a}&a<x<b\\ 1&x>b\end{cases}$
##### 指数分布(E)
$p(x)=\begin{cases}0&x<0\\ \lambda e^{-\lambda x}&x>=0\end{cases}$
称为X符合参数为$\lambda$的指数分布
$F(x)=\begin{cases}0&x<0\\1-e^{-\lambda x}&x>=0\end{cases}$
##### 正态分布(N)
$$p(x)=\frac{1}{\sqrt{2\pi\sigma^2}}e^{-\frac{(x-u)^2}{2\sigma^2}}$$
$$F(x)=\int_{-\infty}^{x}\frac{1}{\sqrt{2\pi\sigma^2}}e^{-\frac{(t-u)^2}{2\sigma^2}}dt$$
- 记为$x$~$N(u,\sigma^2)$
- 单峰对称(关于x=u)，最大值为$\frac{1}{\sqrt{2\pi\sigma}}$
- $\sigma$越大，曲线越平坦，越小，曲线越陡峭
- 规定$\Phi(x)=P(X<=x)$ 
### 随机变量函数分布
#### 离散型随机变量函数
对于Y=g(X)，Y也是离散型随机变量
$P(Y=y_k)=\sum_{i:y_k=g(x_i)}P(X=x_i)$
#### 连续型随机变量函数
X为连续型随机变量，g(x)为连续函数，则Y=g(X)也是连续型随机变量，已知X密度函数为$p_X(x)$,则有:
- Y的分布函数$F_Y(y)=P(g(X)<=y)=\int_{x:g(x)<=y}p_X(x)$
- Y的密度函数$p_Y(y)=F_Y'(y)$
- 一般的，若y=g(x)是严格单调可导函数，则$p_Y(y)=p_X[g^{-1}(y)]|\frac{d}{dy}g^{-1}(y)|$
# 第三章
### 二维随机变量分布函数
(X,Y)为二维随机变量,对于任意实数x,y，有二元函数$F(x,y)=P((X<=x)\cap(Y<=y))=P(X<=x,Y<=y)$称为二维随机变量X，Y的**联合分布函数**，简称分布函数
- F(x,y)分别是x和ν的单调不减函数
- 0<=F(x,y)<=1,且对任意固定的y,$F(-\infty,y)=0$;对任意固定的x,$F(x,-\infty)=0$,以及$F(-\infty,-\infty)=0,F(+\infty,+\infty)=1$
- F(x,y)关于x,y右连续
- 对任意实数$x_2>x_1,y_2>y_1,F(x_2,y_2)-F(x_2,y_1)-F(x_1,y_2)+F(x_1,y_1)>=0$
### 二维离散型随机变量
二维随机变量联合分布率$P(x_i,y_j)=P(X=x_i,Y=y_j)=p_{ij}$
#### 边缘分布以及独立性条件
##### 边缘分布
从二维随机变量分布律中可推导出单个X或Y的分布律，称作边缘分布律$P(X=x_i)=P(x_i,\sum_{j}(Y=y_j))=\sum_jp_{ij}$记作$p_i.$,$P(Y=y_j)=p.j$
##### 独立性
若有$P(x_i,y_i)=P(X=x_i)P(Y=y_i)=pi.p.j$则X与Y独立
#### 常用二维离散性随机变量
##### 三项分布
$$P(i,j)=\frac{n!}{i!j!(n-i-j)!}p_1^ip_2^j(1-p_2-p_1)^{(n-i-j)}$$
- 其中0< p1,p2 <1,p1+p2<1,则称X，Y符合参数为n,p1,p2的三项分布，记为**T(n,p1,p2)**
- **三项分布的边缘分布是二项分布**(进行n次实验，x发生次数为X，概率为p1，y发生次数为Y，概率为p2，都不发生概率为1-p1-p2)
##### 二维超几何分布
$$P(n_1,n_2)=\frac{C^{n_1}_{N_1}C^{n_2}_{N_2}C^{n_3}_{N_3}}{C^{n}_{N}}$$
- 其中n1+n2+n3=n,N1+N2+N3=N
- N个元素分为A,B,C三类，各有N1,N2,N3个，不放回地取出n个，则取出n1个A，n2个B，n3个C的概率为P(n1,n2)
### 二维连续型随机变量
$F(x,y)=\int_{-\infty}^{x}\int_{-\infty}^{y}p(u,v)dvdu$
- p(x,y)>=0
- $F(+\infty,+\infty)=1$
- $F((x,y)\in D)=\iint_{D}p(u,v)dudv$
- 若p(x,y)在x0，y0处连续，则$\frac{\partial ^2F(x,y)}{\partial x\partial y}=p(x,y)$,$P(x_0<x<x_0+ \Delta x,y_0<y<y_0+\Delta y)\approx p(x_0,y_0)\Delta x\Delta y$
#### 边缘分布与独立条件
##### 边缘分布
$p_X(x)=F_X'(x)=\int_{-\infty}^{+\infty}p(x,y)dy$
##### 独立条件
若X与Y独立，则$F(x,y)=F_X(x)F_Y(y)$或$p(x,y)=p_X(x)p_Y(y)$
#### 常见二维连续型随机变量
##### 二维均匀分布
$p(x)=\begin{cases}\frac{1}{D}&(x,y)\in D\\ 0&其他\end{cases}$
##### 二维正态分布
$$p(x,y)=\frac{1}{2\pi\sigma_1\sigma_2\sqrt{1-p^2}}exp(-\frac{1}{1-p^2}[(\frac{x-u_1}{\sigma_1})^2-2p(\frac{x-u_1}{\sigma_1})(\frac{y-u_2}{\sigma_2})+(\frac{y-u_2}{\sigma_2})^2])$$
- $\sigma_1>0,\sigma_2>0,|p|<1$，称X，Y服从二维正态分布，记作$(X,Y)$~$ N(u_1,u_2,\sigma_1^2,\sigma_2^2,p)$
- X,Y的边缘分布为X~$N(u_1,\sigma_1^2)$ ,Y ~$N(u_2,\sigma_2^2)$
- X,Y独立的充要条件为p=0
### 条件分布
#### 离散型随机变量
$p(x=x_i,y=y_j)=\frac{pij}{p.j}$
#### 连续型随机变量
- 定义:$F_{X|Y=y}(x)=F(x,Y=y)=\lim_{\epsilon\to 0}\frac{F(x,y+\epsilon)-F(x,y)}{F_Y(y+\epsilon)-F_Y(y)}$，化简可得原式等于$\int_{-\infty}^{x}\frac{p(u,y)}{p_Y(y)}du$
- $p_{X|Y=y}(x)=\frac{p(x,y)}{p_Y{y}}$
### 二维随机变量函数分布
#### 离散随机变量函数分布
$G(x,y),pG(g)=\sum p(G(x,y)=g)$
#### 连续型随机变量函数分布
$F_Z(z)=\iint p(x,y)~(Z(x,y)<z)$
#### 和与差的分布
Z=X+Y
$F_Z(z)=\iint p(x,y)dxdy$
$p_Z(x)=\int_{-\infty}^{+\infty}p_X(x)p_Y(z-x)dx=\int_{-\infty}^{+\infty}p_X(z-y)p_Y(y)dy$(卷积公式)
#### 积与商的分布
- Z=XY
$p_Z(z)=\int_{-\infty}^{+\infty}p(x,\frac{z}{x})\frac{1}{|x|}dx=\int_{-\infty}^{+\infty}p(\frac{z}{y},y)\frac{1}{|y|}dy$
- Z=X/Y
$p_Z(z)=\int_{-\infty}^{+\infty}p(x,zx)|x|dx=\int_{-\infty}^{+\infty}p(zy,y)|y|dy$
#### max与min的分布
- max
$F_M(z)=F_X(Z)F_Y(Z)$
- min
$F_N(z)=1-[1-F_X(z)][1-F_Y(z)]$
- 可拓展至n个
$z=f(x,y),y=g(x,z)有\iint p(x,y)dxdy=\iint p(x,z)|\frac{\partial y}{\partial z}|dxdz$
# 第四章
### 数学期望
#### 离散型随机变量的数学期望
$E(x)=\sum_{i}x_ip_i$
##### 二项分布的数学期望
$E(x)=\sum_{k=0}^nkp_k=np$
(使用期望的线性性质)
##### 泊松分布的数学期望
$E(x)=\sum_{k=0}^{\infty}k\frac{\lambda^k}{k!}e^{-\lambda}=\lambda$
（使用$e^\lambda=\sum_{j=0}^{\infty}\frac{\lambda^j}{j!}$进行计算）
##### 几何分布的数学期望
$E(x)=\sum_{k=0}^{\infty}k(1-p)^{k-1}p^k=\frac{1}{p}$
##### 连续型随机变量的数学期望
$E(x)=\int xp(x)dx$(积分需收敛)
x>0时，$E(X)=\int^{\infty}_0{xp(x)}dx=\int^{\infty}_0{P(X>x)}dx$
##### 均匀分布的数学期望
$EX=\frac{a+b}{2}$
##### 指数函数的数学期望
$EX=\int \lambda xe^{-\lambda x}dx=\frac{1}{\lambda}$
##### 正态分布的数学期望
$EX=u$
#### 数学期望的性质
##### 线性(不要求独立)
$E(aX+bY)=aE(X)+bE(Y)$
##### 乘机(X与Y需不相关)
$E(XY)=E(X)E(Y)$
#### 数学期望函数的计算
- $z=g(x,y),E(z)=\iint g(x,y)p(x,y)dxdy$
### 方差
若$E[X-E(X)]^2$存在，则称之为X的方差，记为D(X)或Var(X)
- $D(X)=EX^2-(EX)^2$
##### 均匀分布的方差
$D(X)=EX^2-(EX)^2=\frac{(b-a)^2}{12}$
##### 指数分布的方差
$D(X)=EX^2-(EX)^2=\lambda^{-2}$
##### 正态分布的方差
$$D(X)=\frac{\sigma^2}{\sqrt{2\pi}}\int_{-\infty}^{+\infty}t^2e^{\frac{-t^2}{2}}dt=\sigma^2[-\frac{1}{\sqrt{2\pi}}te^{\frac{-t^2}{2}}|^{+\infty}_{-\infty}+\frac{1}{\sqrt{2\pi}}\int^{+\infty}_{-\infty}e^{\frac{-t^2}{2}}dt]=\sigma^2$$
##### 泊松分布的方差
$D(X)=EX^2-(EX)^2=E(X(X-1))+EX-(EX)^2=\lambda$
##### 二项分布的方差
$D(X)=np(1-p)$
##### 几何分布的方差
$D(X)=\frac{1-p}{p^2}$
#### 方差的性质
- 常数的方差为0
- a、b为任意有限常数，若X的方差存在，则有$D(aX+b)=a^2D(X)$
- 对于任意的随机变量X和Y，若X和Y的方差同时存在，则$D(X\pm Y)=D(X)+D(Y)\pm 2E[(X-EX)(Y-EY)]$,特别的，当X和Y独立时，$D(X+Y)=D(X)+D(Y)$
#### 切比雪夫不等式
$P(|X-EX|>=\sigma)<=\frac{DX}{\sigma^2}$
### 协方差
对于随机变量X和Y，若EX、EY、EXY均存在，则称$E[(X-EX)(Y-EY)]$为X和Y的**协方差**，记为$cov(X,Y)$
- $D(X\pm Y)=D(X)+D(Y)\pm 2cov(X,Y)$
- $cov(X,Y)=E[(X-EX)(Y-EY)]$
- $cov(X,Y)=E(XY)-EXEY$
#### 协方差的性质
- $cov(X,Y)=cov(Y,X)$
- $cov(aX+c,bY+d)=abcov(X,Y)$
- $cov(X_1+X_2,Y)=cov(X_1,Y)+cov(X_2,Y)$
- 若X和Y独立，则$cov(X,Y)=0$
#### 柯西-施瓦兹不等式
$[cov(X,Y)]^2<=D(X)D(Y)$
当且仅当存在a，b使得$P(Y=aX+b)=1$时取等
### 相关系数
- X的**标准化随机变量**$X^*=\frac{X-EX}{\sqrt{D(X)}}$
- 称$\frac{cov(X,Y)}{\sqrt{D(X)D(Y)}}$为X和Y的相关系数，记为$p_{XY}或Corr(X,Y)$,大于0则正相关，小于0则负相关
- 由柯西-施瓦兹不等式可知相关系数满足$p_{XY}<=0$且当且仅当存在a，b使得$P(aX+b=Y)=1$时成立
- 若$p_{XY}=0$,则称X和Y线性无关或不相关
#### 相关系数的性质
- 若X和Y独立，则X和Y不相关，反之未必成立
- 下面四个命题相互等价：1.$p_{XY}=0$,2.$cov(X,Y)=0$,3.$E(XY)=EXEY$,4.$D(X\pm Y)=D(X)+D(Y)$
### 矩
定义$EX^k$为X的k阶原点或k阶矩，称$E(X-EX)^k$为X的k阶中心矩 
# 第五章
### 大数定理
设$Y_1,Y_2......Y_n$是随机变量序列，若存在常数a，对任意给定的$\sigma>0$，有$\lim_{n\to \infty}P(|Y_n-a|>\sigma)=0$,则称$Y_1,Y_2......Y_n$依概率收敛于a，记为$Y_n\xrightarrow{\text{P}}a$
定义：$X_1,X_2......X_n$为随机变量序列，若有$\lim_{n\to \infty}P(|\frac{1}{n}\sum^n_{k=1}X_k-\frac{1}{n}\sum^n_{k=1}EX_k|>=\sigma)=0$
或
$\lim_{n\to \infty}P(|\frac{1}{n}\sum^n_{k=1}X_k-\frac{1}{n}\sum^n_{k=1}EX_k|<\sigma)=1$
则称${X_n}$符合大数定理
- **切比雪夫大数定理**：设$X_1,X_2...$为两两互不相关的随机变量序列，其方差一致有界，即存在C使得$DX_k<C$对任意k都成立。则Xn符合大数定理
- **独立同分布大数定理**：设$X_1,X_2...$为相互独立且分布相同的随机变量序列，数学期望存在，$EX_n=u$，则Xn符合大数定理
- **伯努利大数定理**：设nA为n重伯努利实验中A发生的次数，A发生的概率为p，对任意的$\epsilon>0有\lim_{n\to \infty}P(|\frac{n_A}{n}-p|>=\epsilon)=0$
### 中心极限定理
定义：若随机变量X满足EX=0，DX=1，则称X为标准化随机变量
对于任意标准化随机变量X，令$Y=\frac{X-E(X)}{\sqrt {D(X)}}$,则Y为标准化随机变量
- **独立同分布中心极限定理**：随机变量序列$X_1,X_2...X_n$独立同分布，数学期望和方差均存在，$EX_k=u,DX_k=\sigma^2>0$,则对任意x有$$\lim_{n\to \infty}P(\frac{\sum^n_{k=1}X_k-nu}{\sqrt n\sigma}<=x)=\int^x_{-\infty}\frac{1}{\sqrt {2\pi}}e^{-\frac{t^2}{2}}dt=\Phi(x)$$
- **拉普拉斯中心极限定理**：设$u_n$是n重伯努利试验中A发生的次数，每次试验中A发生的概率为p，q=1-p，则对任意的x有：$$\lim_{n\to \infty}P(\frac{u_n-np}{\sqrt{npq}}<=x)=\frac{1}{2\pi}\int^x_{-\infty}e^{-\frac{t^2}{2}}dt=\Phi(x)$$
# 第六章
### 总体与样本
样本需有的条件：
- 代表性，样本的每个分量$X_i$都与总体X有相同的分布
- 独立性，$X_1,X_2......X_n$为相互独立的随机变量
设总体X的分布函数为F(x),则样本$(X_1,X_2...X_n)$的分布函数为$F(x_1,x_2...x_n)=\Pi^n_{i=1}F(x_i)$,若总体为连续型随机变量，其概率密度函数为p(x),则样本$(X_1,X_2...X_n)$的概率密度函数为$p(x_1,x_2...x_n)=\Pi^n_{i=1}p(x_i)$
### 统计量与抽样分布
定义：设$X_1,X_2...X_n$为总体X的一个样本，$T(x_1,x_2...x_n)$为不含任何未知参数的函数，则称$T(X_1,X_2...X_n)$为一个统计量，常见统计量有：
- $\overline X=\frac{1}{n}\sum^n_{i=1}X_i$为样本均值
- $S^2=\frac{1}{n-1}\sum^n_{i=1}(X_i-\overline X)^2$为样本方差
- $S^{*2}=\frac{1}{n}\sum^n_{i=1}(X_i-\overline X)^2$为样本二阶中心矩
- $S=\sqrt{\frac{1}{n-1}\sum^n_{i=1}(X_i-\overline X)^2}$为样本标准差
- $A_k=\frac{1}{n}\sum^n_{i=1}X^k_i$为样本k阶原点矩
- $B_k=\frac{1}{n}\sum^n_{i=1}(X_i-\overline X)^k$为样本k阶中心矩

由极限理论可推得$\frac{\sum_{i=1}^n X_i-nu}{\sqrt n \sigma}\to N(0,1).因此\overline X\sim N(u,\frac{\sigma^2}{n})$
### 正态总体
#### 重要分布
##### $X^2$分布
设$X_1,X_2...X_n$为独立同分布的随机变量，均服从N(0,1)，则称随机变量$X_n=\sum^n_{i=1}X_i^2$为服从自由度为n的$X^2$分布，记为$X_n^2$~$X^2(n)$
$X^2$在x大于0的密度函数为$p(x)=\frac{1}{2^{-\frac{n}{2}}\Gamma(n/2)}e^{-\frac{2}{x}}x^{\frac{n}{2}-1}$
此分布具有以下性质：
1. 若$X^2_1\sim X^2(n_1),X^2_2\sim X^2(n_2)$,且$X_1^2与X_2^2$相互独立，则有$X^2_1+X^2_2\sim X^2(n_1+n_2)$
2. 若$X^2\sim X^2(n)$,则$E(X^2)=n,D(X^2)=2n$

定理：设$X_1,X_2...X_n$为独立同分布的随机变量，均服从N(0,1)，又设$Q_1+Q_2+...Q_k=\sum^n_{i=1}X^2_i$，其中$Q_i(i=1,2...k)是秩为n_i的X_1,X_2...X_n的非负二次型，则Q_i相互独立且分别服从自由度为n_i的X^2分布的充要条件为：n_1+n_2...+n_k=n$
##### t分布
定义：$设X\sim N(0,1),Y\sim X^2(n)$,且X与Y相互独立，则称随机变量$T=\frac{X}{\sqrt{Y/n}}$为服从自由度为n的t分布，记为$T\sim t(n)$
t分布的密度函数为当自由度为 n时：$$p(x) = \frac{\Gamma\left(\frac{n+1}{2}\right)}{\sqrt{n\pi}\,\Gamma\left(\frac{n}{2}\right)} \left(1 + \frac{x^2}{n}\right)^{-\frac{n+1}{2}}$$
##### F分布
定义：设$U\sim X^2(n_1),V\sim X^2(n2)$,且U与V相互独立，则称随机变量$F=\frac{U/n_1}{V/n_2}$为服从自由度为$(n_1,n_2)$的F分布，记为$F\sim F(n_1,n_2)$
F分布的密度函数为
- 若$F\sim F(n_1,n_2),则\frac{1}{F}\sim F(n_2,n_1)$
- 若$T\sim t(n),则T^2\sim F(1,n)$
#### 上$\alpha$分位点
定义：设X是一个随机变量，对于给定的数$\alpha(0<\alpha<1)$,则称满足条件$P(X>\lambda_\alpha)=\alpha$的实数$\lambda_\alpha$为$X的上\alpha分位点$
#### 正态总体的样本均值与样本方差的分布
定理：
1. $\overline X\sim N(u,\frac{\sigma^2}{n})$
2. $\frac{(n-1)S^2}{\sigma^2}\sim X^2(n-1)$
3. $\overline X$与$S^2$相互独立

推论：
1. 设$X_1,X_2...X_n$是来自正态总体$N(u,\sigma^2)$的一个样本，则$T=\frac{\sqrt{n}(\overline X-u)}{S}\sim t(n-1)$
2. 设$X_1,X_2...X_{n_1}$是来自正态总体$N(u_1,\sigma_1^2)$的一个样本，$Y_1,Y_2...Y_{n_2}$是来自正态总体$N(u_2,\sigma_2^2)$的另一个样本，两样本互相独立，样本方差分别为$S_1^2,S_2^2$,则$F=\frac{S_1^2\sigma_2^2}{S_2^2\sigma_1^2}\sim F(n_1-1,n_2-1)$
3. 设$X_1,X_2...X_{n_1}$是来自正态总体$N(u_1,\sigma^2)$的一个样本，$Y_1,Y_2...Y_{n_2}$是来自正态总体$N(u_2,\sigma^2)$的另一个样本，两样本互相独立，则$T=\sqrt{\frac{n_1n_2(n_1+n_2-2)}{n_1+n_2}}\frac{(\overline X-\overline Y)-(u_1-u_2)}{\sqrt{(n_1-1)S_1^2-(n_2-1)S_2^2}}\sim t(n_1+n_2-2)$
### 以下是第七章与第八章用到的四个重要式子：
1. $\frac{\overline X-u}{\sigma/\sqrt n}\sim N(0,1)$
2. $\frac{(n-1)S^2}{\sigma^2}\sim X^2(n-1)$($\overline X与S^2$相互独立)
3. $T=\frac{\overline X-u}{X/\sqrt n}\sim t(n-1)$
4. $X^2=\frac{1}{\sigma^2}\sum^n_{i=1}(X_i-u)^2\sim X^2(n)$
# 第七章
### 点估计
定义：假设总体的分布为$F(X:\theta),\theta$为向量，根据样本$X_1,X_2...X_n$构造一个统计量$\hat\theta(X_1,X_2...X_n)$作为$\theta$的估计，称$\hat\theta(X_1,X_2...X_n)$为估计量，将$x_1,x_2...x_n$带入$\hat\theta$得到的具体值$\hat\theta(x_1,x_2...x_n)$称为估计值，这样的估计称为**点估计**
**矩估计**：假设有k个参数需要估计，则计算样本矩$u_1,u_2...u_k,其中u_i=\frac{1}{n}\sum_{j=1}^{n}x_j^i$,并计算总体矩$A_1,A_2...A_k,其中A_i=EX^i$,令$u_i=A_i$，得到k个线性方程，求解得到k个估计的参数
### 极大似然法估计
有X密度函数为$p(x,\lambda)$,现有样本$X_1,X_2......X_n$，则可以构造$L(\lambda)=\prod_{i=1}^np(x_i,\lambda),\frac{\partial L}{\partial \lambda}=0$即可算出$\lambda$的估计值
### 估计量的评价标准
##### 无偏性
设$\hat \theta(X_1,X_2...X_n)$为参数$\theta$的一个估计量，若有$E[\hat\theta(X_1,X_2...X_n)]=\theta$，则称$\hat\theta是\theta$的无偏估计量
可以证明k阶样本原点矩$A_k$是k阶原点矩$u_k$的无偏估计，样本方差$S^2$是方差$\sigma^2$的无偏估计
渐进无偏估计：$\lim_{n\to \infty}E[\hat\theta(X_1,X_2...X_n)]\to\theta$
##### 均方误差准则
我们希望$\hat\theta与\theta$的误差越小越好
均方误差准则：$M(\hat\theta,\theta)=E(\hat\theta-\theta)^2$越小越好，$M(\hat\theta,\theta)=D(\hat\theta)+(E\hat\theta-\theta)^2$,若为无偏估计，则均方误差就是方差
##### 一致性
若对任意$\theta$有$\hat\theta_n\xrightarrow{\text{P}}\theta$，则称$\hat\theta_n是\theta$的一致估计量
### 区间估计
定义：设$\theta$是总体X的未知参数，$X_1,X_2...X_n$是来自总体X的样本。若对事先给定的常数a，存在两个统计量$\hat\theta_1(X_1,X_2...X_n)\hat\theta_2(X_1,X_2...X_n)有P(\hat\theta_1<\theta<\hat\theta_2)=1-a，则称区间(\hat\theta_1,\hat\theta_2)是\theta$的置信度为1-a的置信空间，$\hat\theta_1,\hat\theta_2$分别称为置信下限和置信上限，1-a称为置信度和置信系数,若有$P(\hat\theta<\theta)=1-a，称\hat\theta$为$\theta$的置信度为1-a的单侧置信空间，$\hat\theta$称为置信度为1-a的单侧置信下限，上限同理
### 公式推导
##### 正态总体$N(u,\sigma^2)$中均值u的置信空间
1. $\sigma^2$已知：利用$U=\frac{\overline X-u}{\sigma/\sqrt n}\sim N(0,1)$,可推导出u的置信度为1-a的置信区间为$(\overline X-u_{a/2}\frac{\sigma}{\sqrt n},\overline X+u_{a/2}\frac{\sigma}{\sqrt n})$
2. $\sigma^2$未知：利用$T=\frac{\sqrt n(\overline X-u)}{S}\sim t(n-1)$可推导出u的置信度为1-a的置信区间为$(\overline X-t_{a/2}(n-1)\frac{S}{\sqrt n},\overline X+t_{a/2}(n-1)\frac{S}{\sqrt n})$
##### 正态总体$N(u,\sigma^2)$中$\sigma^2$的置信空间
1. u未知：利用$(n-1)S^2/\sigma^2\sim X^2(n-1)$,可推导出$\sigma^2$的置信度为1-a的置信区间为$(\frac{(n-1)S^2}{X^2_{a/2}(n-1)},\frac{(n-1)S^2}{X^2_{1-a/2}(n-1)})$
##### 两个正态总体$N(u_1,\sigma_1^2),N(u_2,\sigma_2^2)$的均值差$u_1-u_2$的置信区间
1. $\sigma_1^2,\sigma_2^2$均已知：将$X-Y看作N(u_1-u_2,\sigma_1^2+\sigma_2^2)$,利用正态总体已知方差推到置信区间的公式可得：置信度为1-a的置信区间为$(\overline X-\overline Y-u_{a/2}\sqrt{\frac{\sigma_1^2}{n_1}+\frac{\sigma_2^2}{n_2}},\overline X-\overline Y+u_{a/2}\sqrt{\frac{\sigma_1^2}{n_1}+\frac{\sigma_2^2}{n_2}})$
2. $\sigma_1^2=\sigma_2^2$但未知：利用$T=\sqrt{\frac{n_1n_2(n_1+n_2-2)}{n_1+n_2}}\frac{(\overline X-\overline Y)-(u_1-u_2)}{\sqrt{(n_1-1)S_1^2+(n_2-1)S_2^2}}\sim t(n_1+n_2-2)$,可推导得到$u_1-u_2$置信度为1-a的置信区间为$(\overline X -\overline Y- t_{a/2}(n_1+n_2-2)S_w\sqrt{\frac{1}{n_1}+\frac{1}{n_2}},\overline X -\overline Y+ t_{a/2}(n_1+n_2-2)S_w\sqrt{\frac{1}{n_1}+\frac{1}{n_2}})$,其中$S_w=\sqrt{\frac{(n_1-1)S_1^2+(n_2-1)S_2^2}{n_1+n_2-2}}$
##### 两个正态总体$N(u_1,\sigma_1^2),N(u_2,\sigma_2^2)$的方差比$\frac{\sigma_1^2}{\sigma_2^2}$的置信区间
1. $u_1,u_2$未知时：利用$F=\frac{S_1^2\sigma_2^2}{S_2^2\sigma_1^2}\sim F(n_1-1,n_2-1)$,可推导出$\frac{\sigma_1^2}{\sigma_2^2}$置信度为1-a的置信区间为$(\frac{S_1^2}{S_2^2}\frac{1}{F_{a/2}(n_1-1,n_2-1)},\frac{S_1^2}{S_2^2}\frac{1}{F_{1-a/2}(n_1-1,n_2-1)})$
##### 非正态总体均值的区间估计(大样本法)
分布均值为u，方差已知，根据中心极限定理$\frac{\sum_{i=1}^{n}X_i-nu}{\sqrt n \sigma}\to N(0,1)$,若$\sigma未知$可用样本标准差S代替，可解得u的置信度为1-a的置信区间为$(\overline X-u_{a/2}\frac{S}{\sqrt n},\overline X+u_{a/2}\frac{S}{\sqrt n})$
# 第八章
### 假设检验的基本概念
根据问题提出原假设$H_0$和对立假设$H_1$,可根据小概率a确定临界值和拒绝域，根据样本算出观察值，看是否落在拒绝域中判断假设是否成立
### 公式推导
##### 单个正态总体均值u的假设检验
1. $\sigma^2$已知：检验统计量为$U=\frac{\overline X-u_0}{\sigma/\sqrt n}$,拒绝域为$W:{|U|>=u_{a/2}}$
2. $\sigma^2$未知：利用样板标准差$S=\sqrt{\frac{1}{n-1}\sum_{i=1}^{n}(X_i-\overline X)^2}代替\sigma$,可得$T=\frac{\overline X-u_0}{S/\sqrt n}$,拒绝域为$W:{|T|>=t_{a/2}(n-1)}$
##### 两个正态总体均值差的检验
1. $\sigma_1^2,\sigma_2^2$已知：检验统计量$U=\frac{\overline X-\overline Y}{\sqrt{\frac{\sigma_1^2}{n_1}+\frac{\sigma_2^2}{n_2}}}$,拒绝域为$W:{|U|>=u_{a/2}}$
2. $\sigma_1^2=\sigma_2^2$但未知：检验统计量$T=\sqrt{\frac{n_1n_2(n_1+n_2-2)}{n_1+n_2}}\frac{\overline X-\overline Y}{\sqrt{(n_1-1)S_1^2+(n_2-1)S_2^2}}$,拒绝域$W:{|T|>=t_{a/2}(n_1+n_2-2)}$
##### 单个正态总体方差的假设检验
u未知时：检验统计量$X^2=\frac{(n-1)S^2}{\sigma^2}$,拒绝域为$W:X^2<=X^2_{1-a/2}(n-1)\cup X^2>=X^2_{a/2}(n-1)$
##### 两个正态总体的方差比的假设检验
均值均未知，检验统计量$F=\frac{S_1^2\sigma_2^2}{S_2^2\sigma_1^2}\sim F(n_1-1,n_2-1)$,拒绝域$W:F<=F_{1-a/2}(n_1-a,n_2-1)\cup F>=F_{a/2}(n_1-a,n_2-1)$