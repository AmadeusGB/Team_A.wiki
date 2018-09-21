# 1.背景

加密数字货币最近人气飙升，引起了很多投资者的兴趣。尽管加密数字货币可能承担着和互联网技术本身一样深远愿景，但是因为剧烈的价格波动，阻碍了它们作为交易媒介和价值尺度的工具去使用（货币的三大职能中的两个）。潜在的解决办法是创造一种价值稳定的货币（通常称作”稳定币“），在这个方案中，发行者向客户分配一定量的加密数字货币，以换取相应数量比如美元的法币，汇率固定为 1:1。由于美元是非常理想的交易媒介，并且是全世界都接受的交易单位，因此它是稳定币的理想锚定。

# 2.属性

Gemini dollar 是一个拥有如下特征的加密通证：

1. 由纽约的一家信托公司发行；
2. 和美元 1:1 严格锚定；
3. 在以太坊网络[1]上遵循ERC20 代币标准构建而成。

Gemini dollar 是一种稳定价值币，结合了美元的信誉和价值稳定特性。具备加密数字货币的技术优势并受美国监管部门的监督。作为一个符合 ERC20 的代币，Gemini dollar 可以在以太坊网络上进行转账。

Gemini dollar 在从Gemini 平台提现时创建，而在存入 Gemini 平台时被赎回或者“销毁”。

# 3.代码分析
## 3.1 LockRequestable合约
该合约由构造函数LockRequestable()和内部函数generateLockId()所组成。该函数用于产生唯一标识符。
### 3.1.1 构造函数LockRequestable
对lockRequestCount变量进行初始化，初始化为0。
### 3.1.2 内部函数generateLockId
返回一个keccak256哈希，参数由block.number、address和lockRequestCount所组成。

## 3.2 CustodianUpgradeable合约
该合约由构造函数CustodianUpgradeable()、requestCustodianChange()、confirmCustodianChange()、getCustodianChangeReq()所组成。该合约的目的，是可继承可升级的合约模型实现。

首先定义一个CustodianChangeRequest的结构体，定义地址变量proposedNew。该结构体的主要目的，当合约升级时，迁移合约地址。

