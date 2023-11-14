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

UPI：user payload identifier

### Core HEC(cHEC) field

HEC:Header Error Control

## GFP payload area

该区域有payload header、payload information field和payload FCS三部分组成。

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/4c19737e-d052-4680-a6b5-c58e55854ce6)

### Payload header

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/91645208-2611-4abf-b14b-d0d82cf664f0)

Payload heaer是一个可变长度字段，区间为4~64字节。

**GFP type field**

该字段组成如下图：

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/2e4362af-caf6-4632-81f1-ddc2f19fcef1)

PTI： payload type identifier，一共3bit。表示是用户数据还是用户管理帧。

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/4857b454-d9e0-4a3e-8999-a0df42eaa33a)

PFI：payload fcs indicator

A one-bit subfield of the Type field indicating the presence (PFI = 1) or absence (PFI = 0) of the 
Payload FCS field. 

EXI：extension header identifier

扩展头定义相关字段。

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/8746aa17-3aa8-49a5-b8d7-bbe4f6290852)

**tHEC**

采用crc16算出的2字节来保护Type field的完整性？

**GFP extension headers**

**Extension HEC field**

采用crc16算出的字节来保护extension header的完整性？

## Payload information field

该字段长度为 0~65535-X 字节，其中x是payload header的大小。

**Payload Frame Check Sequence filed(pFCS)**

该字段为可选的4字节crc32.

## Payload area scrambling

GFP有效载荷区域进行加扰,加扰方式如下：

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/36c4cd40-2f3f-4831-aaf4-2693e043bd0f)

## GFP client frames

### Client data frames

对应core header中各字段的定义如下：

• PTI = 000. 
• PFI = Payload specific. 
• EXI = Payload specific. 
• UPI = Payload specific. 

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/0d5bc9c8-5212-48f6-b37f-b9aa63830676)

### client management frames

对应core header中各字段的定义如下：

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/c811e82f-2de8-4bd6-9083-7517813f990f)

## GFP control frames

### GFP idle frames

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/573efa2e-261a-4fea-8148-76569f01cd08)

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/fd132fb0-da45-48f1-ae37-fe90eebfb42f)

没有载荷，只有core header字段，并且PLI和cHEC全部为0。但会异或上图中的值。

### other control frames

Control frames with PLI = 1, 2, or 3 are for further study. 

## GFP frame-level functions

GFP 帧封装和解封装的示意图。

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/e374a845-36f8-4a0e-b059-10070b2f1b68)

### Payload-specific aspects for frame-mapped GFP 

**Ethernet MAC payload**

![image](https://github.com/caobangwei/fpga_rd/assets/148736468/dfc92f43-0872-44e4-a5fb-e9e75422f971)







