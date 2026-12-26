# GNN
**Recurrent Neural Network，循环神经网络。**
每次处理一个新的输入时，都会参考之前保存的信息
![[S2nFdyvE2ud8pza7Wy7cOaQZAKbHIJKnvupJpKeN_QCqn-5n_CNZNZrHnBy7d30me9uPli7X0dPkT2U67fMAcMHWj5_pu1BnYR2KMzecDCBH60AQrJUjEWlsYu821UDYHHHeYCWBvKNYOGpyJI2c-OT-l3m2vwhOWNCtdT8L7x0zAnoen914gYl2RI1jytFl.jpg]]
状态更新公式:
![[Pasted image 20261221112126.png]]

| 符号    | 含义                 |
| ----- | ------------------ |
| x_t   | 当前时间步的输入           |
| h_t   | 当前时间步的隐藏状态         |
| h_t-1 | 上一个时间步的隐藏状态        |
| W_ih  | 输入到隐藏状态的权重矩阵       |
| W_hh  | 上一隐藏状态到当前隐藏状态的权重矩阵 |
| b     | 偏置                 |
| tanh  | 激活函数               |
也就是状态等于:当前输入x + 之前的状态h

缺点:因为使用的是这样一直往上叠加,越之前的信息占比越小,早期信息容易丢失

# GRU
**Gated Recurrent Unit，门控循环单元**
是在 RNN 基础上改进的一种循环神经网络结构,门控机制可以理解为：网络在处理新信息时，能够控制旧信息应该保留多少，以及新信息应该引入多少。

引入了两个门:(σ函数会输出一个0到1之间的向量)
1. 更新门:之前的信息应该保留多少，当前的信息应该写入多少。
 ![[Pasted image 20261226130840.png]]
2. 重置门
![[Pasted image 20261226130856.png]]


最终GRU加上两个门的计算公式:
![[Pasted image 20261226131102.png]]
表示加上了重置门计算出的候选隐藏状态,重置门越接近1,对应的历史信息会被保留

![[Pasted image 20261226131111.png]]
最终的隐藏状态 = 保留的旧信息 + 引入的新信息