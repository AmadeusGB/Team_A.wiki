本文主要目的是梳理openzeppelin库中常用library中function的用法，包括：
* math
* ownership
* payment
* token

# 1.math
Math.sol  
***

该.sol主要功能，筛选两个数中最大或最小的，位数64或256。

* `max64(uint64 a, uint64 b) internal pure returns (uint64)`
对比两个64位无符号整型数字，取两者中大的，internal pure类型；

* `min64(uint64 a, uint64 b) internal pure returns (uint64)`
对比两个64位无符号整形数字，取两者中小的，internal pure类型；

* `max256(uint256 a, uint256 b) internal pure returns (uint256)`
对比两个256位无符号整形数字，取两者中大的，internal pure类型；

* `min256(uint256 a, uint256 b) internal pure returns (uint256)`
对比两个256位无符号整形数字，取两者中小的，internal pure类型；

# 2.ownership

# 3.payment

# 4.token
* ## 4.1 ERC20

* ## 4.2 ERC721



