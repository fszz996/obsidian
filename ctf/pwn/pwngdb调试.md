打开出现的界面是`context` , 从上向下记录了
1. rigisters 寄存器
2. disasm 汇编指令
3. stack 栈
4. backstack 调用链

# 调试命令
查看信息:
- p -打印内容
- /x -以16进制显示
- $ -取寄存器里面的值
- x -检查内存
        用/加不同的指令可以用不同的方式查看
        - /10i -查看10个汇编指令
        - /10x -以16进制
        - 10wx -4字节数据
        - 10s -字符串 

控制程序:
- r -启动调试(run)
- c -继续执行(continue)
- si -执行一个汇编指令,进入函数(stepi)
- ni -执行一个汇编指令,不进入函数(nexti)
- finish -执行到当前函数返回
- b -设置断点
- b \*<地址> -按照地址设置断点
- delete 删除断点
- monitor system_reset -重置程序
- disas 反汇编

# gdb远程调试
启动启动脚本boot.sh
```shell
qemu-system-arm \
    -M microbit \
    -cpu cortex-m0 \
    -nographic \
    -serial tcp:127.0.0.1:2333,server,nowait\
    -kernel main \
    -S \
    -gdb tcp::1234
```
使用gdb-multiarch ./main加载调试信息
远程链接target remote :1234

# 和pwntools协作
在py脚本中加入下面的内容
```python
context.arch='arm'
```
指定程序架构,放在开头
```python
pause()
```
放在创建了运行对象后,暂停运行,等待gdb启动

