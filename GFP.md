# 名词解释
PDU：product data unit

# GFP帧

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/c9738546-99aa-4781-8267-f3a4b8c9d450)

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/2191ae82-3d41-474e-bae8-c23730f146a7)

## GFP core header

GFP core header共由4字节组成，分别为2 Bytes的PLI字段和2 Bytes cHEC字段，如下图所示：

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/92fdfff0-39d5-4ce0-89f1-3c3031a983e2)

### Payload Length Indicator(PLI) field

表示GFP中有效载荷区域的长度。

### Core HEC(cHEC) field

HEC:Header Error Control

## GFP payload area

该区域有payload header、payload information field和payload FCS三部分组成。

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/4c19737e-d052-4680-a6b5-c58e55854ce6)

### Payload header

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/91645208-2611-4abf-b14b-d0d82cf664f0)

Payload heaer是一个可变长度字段，区间为4~64字节。

