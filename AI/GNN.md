**Recurrent Neural Network，循环神经网络。**
每次处理一个新的输入时，都会参考之前保存的信息
![[S2nFdyvE2ud8pza7Wy7cOaQZAKbHIJKnvupJpKeN_QCqn-5n_CNZNZrHnBy7d30me9uPli7X0dPkT2U67fMAcMHWj5_pu1BnYR2KMzecDCBH60AQrJUjEWlsYu821UDYHHHeYCWBvKNYOGpyJI2c-OT-l3m2vwhOWNCtdT8L7x0zAnoen914gYl2RI1jytFl.jpg]]
状态更新公式:
![[Pasted image 20261221112126.png]]

| 符号          | 含义                 |
| ----------- | ------------------ |
| \(x_t\)     | 当前时间步的输入           |
| \(h_t\)     | 当前时间步的隐藏状态         |
| \(h_{t-1}\) | 上一个时间步的隐藏状态        |
| \(W_{ih}\)  | 输入到隐藏状态的权重矩阵       |
| \(W_{hh}\)  | 上一隐藏状态到当前隐藏状态的权重矩阵 |
| \(b\)       | 偏置                 |
| \(\tanh\)   | 激活函数               |
也就是当前输入对隐藏的影响加上之前的记忆对当前隐藏状态