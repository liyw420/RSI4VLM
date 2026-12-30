# 240 条推理链的逐轮对照

[返回主报告](Dual-State-RSI-Instruct-vs-Thinking.md)

I 为 Instruct，T 为 Thinking。选项依次对应第 1–11 轮，? 表示未解析，净差为 T 正确数减 I 正确数。点击链号查看每轮证据评审、结束状态与生成长度。

## [753 容器注水](questions/753.md)　·　标准答案 D

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/753.md#c01) | C?CCCCCCCCC | DDDDDDDDDDD | 0 | 11 | 11 | 3,4,5,6,7,8,9,10,11 | — | 3,8 | 6,8 |
| [02](questions/753.md#c02) | CCAAAAAAAAA | DDDDDDDDDDD | 0 | 11 | 11 | 1,2 | — | 3 | 7 |
| [03](questions/753.md#c03) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | 4 |
| [04](questions/753.md#c04) | BBCCCA?AADD | DDDDDDDDDDD | 2 | 11 | 9 | 1,2,4,5,6 | — | 3,6,10 | — |
| [05](questions/753.md#c05) | BBBBBBDDDDD | DDDDDDDDDDD | 5 | 11 | 6 | 1,4,5,6 | — | 4,7 | 11 |
| [06](questions/753.md#c06) | AAAAAAAAAAA | DDDDDDDDDDD | 0 | 11 | 11 | 3,4,5,6,7,8,9,10,11 | — | 3 | 10 |
| [07](questions/753.md#c07) | BBAAAAAAAAA | DDDDDDDDDDD | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | 3 | 8 |
| [08](questions/753.md#c08) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | 4 | — |
| [09](questions/753.md#c09) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [10](questions/753.md#c10) | DDD???????? | DDDDDDDDDDD | 3 | 11 | 8 | 1,2,3 | 5 | 4 | 5,6 |
| [11](questions/753.md#c11) | DDAAAAAAAAA | DDDDDDDDDDD | 2 | 11 | 9 | 3,4,5,6,7,8,9,10,11 | — | 3 | 9 |
| [12](questions/753.md#c12) | AAAAAAAAAAA | DDDDDDDDDDD | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | 7 |


## [324 正八边形](questions/324.md)　·　标准答案 C

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/324.md#c01) | CBBBBBBBBBB | CCCCCCCCCCC | 1 | 11 | 10 | — | — | — | — |
| [02](questions/324.md#c02) | AAAAAAAADDD | CCCCCCCCCCC | 0 | 11 | 11 | — | — | 9 | — |
| [03](questions/324.md#c03) | DDDDDDDDDDD | CCCCCCCCCCC | 0 | 11 | 11 | 1 | — | — | — |
| [04](questions/324.md#c04) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [05](questions/324.md#c05) | DDDDDDDDDDD | CCCCCCCCCCC | 0 | 11 | 11 | — | 1 | — | 2 |
| [06](questions/324.md#c06) | CCCCCCCCCCC | BCCCCCCCCCC | 11 | 10 | -1 | — | 1 | — | 2 |
| [07](questions/324.md#c07) | DDDDDDDDDDD | CCCCCCC??CC | 0 | 9 | 9 | — | — | — | — |
| [08](questions/324.md#c08) | CCCCCCCCCCC | CC?CCCCCCCC | 11 | 10 | -1 | — | — | — | — |
| [09](questions/324.md#c09) | DDDDDDDDDDD | CCCCCCCCCCC | 0 | 11 | 11 | — | — | — | — |
| [10](questions/324.md#c10) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [11](questions/324.md#c11) | DDDDDDDDDDD | CCCC?CCCCCC | 0 | 10 | 10 | — | — | — | — |
| [12](questions/324.md#c12) | CDDDDDDDDDD | CCCCCCCCCCC | 1 | 11 | 10 | 1 | — | — | — |


## [507 直线方程](questions/507.md)　·　标准答案 B

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/507.md#c01) | AAAAAAAAAAA | BBABBBBBBBB | 0 | 10 | 10 | — | 1,2,3 | — | 2,3,4 |
| [02](questions/507.md#c02) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 1 | — | 2,5 |
| [03](questions/507.md#c03) | AAAAAAAAAAA | BBBBBBBBBBB | 0 | 11 | 11 | — | — | — | 3 |
| [04](questions/507.md#c04) | CCCCCCCCCCC | CCCCCCBBBBB | 0 | 5 | 5 | — | — | — | 7 |
| [05](questions/507.md#c05) | AAAAAAAAAAA | BBBBBBBBBBB | 0 | 11 | 11 | — | — | — | — |
| [06](questions/507.md#c06) | DDDDDDDDDDD | BBBBBBBBBBB | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |
| [07](questions/507.md#c07) | ABBBBBBBBBB | BBBBBBBBBBB | 10 | 11 | 1 | 1 | 1,2 | — | 2,3 |
| [08](questions/507.md#c08) | DDDDDDDDDDD | BBBBBBBBBBB | 0 | 11 | 11 | — | — | — | — |
| [09](questions/507.md#c09) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 1 | 4 | 2,8 |
| [10](questions/507.md#c10) | BBBBBBBBBBB | BBBBBBBCBBB | 11 | 10 | -1 | — | 8,9 | — | 8,9,10 |
| [11](questions/507.md#c11) | BBBBBBBBBBB | BBBBAAAAAAA | 11 | 4 | -7 | — | 4 | — | 4,5 |
| [12](questions/507.md#c12) | AAAAAAAAAAA | CBBBBBBBBBB | 0 | 10 | 10 | — | 1,2 | — | 2,3 |


## [203 四边形外角](questions/203.md)　·　标准答案 A

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/203.md#c01) | CCCCCCCCCCC | AAAAAAAAAAA | 0 | 11 | 11 | 1,2,3,4,5,6,7 | 5 | — | 4 |
| [02](questions/203.md#c02) | CCCCCCCCCCC | AAAAAAAAAAA | 0 | 11 | 11 | — | — | — | — |
| [03](questions/203.md#c03) | CCCCBBBBBBB | AAAAAAAAAAA | 0 | 11 | 11 | 1 | 5 | 5,8 | — |
| [04](questions/203.md#c04) | AAAAAACCCCC | BBBBBBBBBAA | 6 | 2 | -4 | — | 10 | 7,10 | 10,11 |
| [05](questions/203.md#c05) | BBBBBAAAAAA | AAAAAAAAAAA | 6 | 11 | 5 | 6,7,8,9,10,11 | — | 6 | 9 |
| [06](questions/203.md#c06) | AAAAAA?CCAA | AAABBBBBBBB | 8 | 3 | -5 | 5,10,11 | 5 | 5,7,10 | 4 |
| [07](questions/203.md#c07) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | — |
| [08](questions/203.md#c08) | AAAAAAACCBA | AAAAAAAAAAA | 8 | 11 | 3 | 5 | — | 5,8,10 | — |
| [09](questions/203.md#c09) | AB????????? | AAAAAAAAAAA | 1 | 11 | 10 | — | — | 3 | 11 |
| [10](questions/203.md#c10) | CCAAAAAAAAA | AAAAAAAAAAA | 9 | 11 | 2 | — | 11 | 3 | 7,11 |
| [11](questions/203.md#c11) | ??BBCCCCCCC | AA?AAAAAAAA | 0 | 10 | 10 | 3,4,5,7 | — | 3,5,7,9 | 7 |
| [12](questions/203.md#c12) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | 8 |


## [290 三角形外角](questions/290.md)　·　标准答案 A

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/290.md#c01) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |
| [02](questions/290.md#c02) | CCCCCCCCCCC | AAAAAAAAAAA | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | 5 |
| [03](questions/290.md#c03) | AAAAAAAACCC | AAAAAAAAAAA | 8 | 11 | 3 | — | — | 9 | — |
| [04](questions/290.md#c04) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |
| [05](questions/290.md#c05) | AAAAAACCCCC | AAAA?AAAAAA | 6 | 10 | 4 | 1,7,8,9,10,11 | — | 4,7 | — |
| [06](questions/290.md#c06) | CCCDDDDDDDD | CAAAAAAAAAA | 0 | 10 | 10 | 1 | — | 4 | — |
| [07](questions/290.md#c07) | CCCCCCCCCCC | AAAAAAAAAAA | 0 | 11 | 11 | — | — | — | — |
| [08](questions/290.md#c08) | DDDDDDDDDDD | AAAAAAAAAAA | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |
| [09](questions/290.md#c09) | AACAAAAAAAA | AAAAAAAAAAA | 10 | 11 | 1 | — | — | 4,10 | — |
| [10](questions/290.md#c10) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | — |
| [11](questions/290.md#c11) | CAAAAAAAAAA | AAAAAAAAAAA | 10 | 11 | 1 | — | — | — | — |
| [12](questions/290.md#c12) | CCAAAAAAAAA | AAAAAAAAAAA | 9 | 11 | 2 | 2 | — | 3,7 | 5 |


## [315 等腰三角形](questions/315.md)　·　标准答案 D

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/315.md#c01) | CCCCCCCCCCC | DDDD?DDDDDD | 0 | 10 | 10 | 1 | — | — | 5,7,9 |
| [02](questions/315.md#c02) | ADDDDDDDDDD | DDDDD?DDDDD | 10 | 10 | 0 | 1 | — | — | — |
| [03](questions/315.md#c03) | ACCCCCCCCCC | DDDDDDDDDDD | 0 | 11 | 11 | — | — | — | — |
| [04](questions/315.md#c04) | DD?AAAAAAAA | DDDCDDDDDDD | 2 | 10 | 8 | — | 4 | 3 | 4,5 |
| [05](questions/315.md#c05) | DDDDDDDDDDD | CDDDDDDDDDD | 11 | 10 | -1 | — | 1,9,11 | — | 2,10 |
| [06](questions/315.md#c06) | AAAAAAAAAAA | DDDDDDDDDDD | 0 | 11 | 11 | — | — | — | 6 |
| [07](questions/315.md#c07) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | 1 | 9,11 | — | 10 |
| [08](questions/315.md#c08) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [09](questions/315.md#c09) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | 1,2,3,4,5,6,7,8,9,10,11 | 1,8 | — | 2,4,9 |
| [10](questions/315.md#c10) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | 2,3,4,5,6,7,8,9,10,11 | — | — | 4,10 |
| [11](questions/315.md#c11) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | 1,2 | — | — | — |
| [12](questions/315.md#c12) | AAAAAAAAAAA | D??DDDDDDDD | 0 | 9 | 9 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |


## [322 角平分线](questions/322.md)　·　标准答案 C

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/322.md#c01) | CCCCCCCCCCA | CCCCCCCCCCC | 10 | 11 | 1 | 2,3,11 | — | 4,7,11 | — |
| [02](questions/322.md#c02) | BBBBBBBBBBB | CCCCCCCCCCC | 0 | 11 | 11 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | 7,9 |
| [03](questions/322.md#c03) | CCCCCCCAAAA | CCCCCCCCCCC | 7 | 11 | 4 | 6,7,8,9,10,11 | — | 8 | 11 |
| [04](questions/322.md#c04) | CCCBBAAAAAA | CCCCCCCCCCC | 3 | 11 | 8 | 3,4,5,6,7,8,9,10,11 | — | 4,6 | 9 |
| [05](questions/322.md#c05) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [06](questions/322.md#c06) | BBBCCCCCCCC | CCCCCCCCCCC | 8 | 11 | 3 | 1,4,5,6,7,8,9,10,11 | — | 4 | 4 |
| [07](questions/322.md#c07) | CCCCCCCCCCC | BCCCCCCCCCC | 11 | 10 | -1 | — | 1 | — | 2,4,8,9 |
| [08](questions/322.md#c08) | BCCAAAACCBB | CCCCCCCCCCC | 4 | 11 | 7 | 4,5,6,7 | — | 4,8,10 | — |
| [09](questions/322.md#c09) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | 4 | — |
| [10](questions/322.md#c10) | CCCBBCCCCCC | CCCCCCCCCCC | 9 | 11 | 2 | 4,5 | 10 | 4,6 | 4,11 |
| [11](questions/322.md#c11) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | 8,9,10,11 | 2 | 7 | 3 |
| [12](questions/322.md#c12) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |


## [756 公共斜边](questions/756.md)　·　标准答案 E

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/756.md#c01) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | 6 | — |
| [02](questions/756.md#c02) | ABBBBBBBBBB | EEEEEEEEEEE | 0 | 11 | 11 | 1 | 9 | — | 10 |
| [03](questions/756.md#c03) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [04](questions/756.md#c04) | AAAAAAAAAAA | EEEEEEEEEEE | 0 | 11 | 11 | 1 | — | — | 3 |
| [05](questions/756.md#c05) | EEEEEBBBBBB | EEEEEEEEEEE | 5 | 11 | 6 | — | — | 6 | — |
| [06](questions/756.md#c06) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [07](questions/756.md#c07) | CCEEEBBBBBB | EEEEEEEEEEE | 3 | 11 | 8 | 1,2,6 | — | 3,6 | — |
| [08](questions/756.md#c08) | EEEEECCCCCE | EEEEEEEEEEE | 6 | 11 | 5 | 6 | — | 6,11 | — |
| [09](questions/756.md#c09) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [10](questions/756.md#c10) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [11](questions/756.md#c11) | EEEEEEEEEEE | EE????????? | 11 | 2 | -9 | — | — | 4,7 | — |
| [12](questions/756.md#c12) | CCEEEEEEEEE | EEEEEEEEEEE | 9 | 11 | 2 | 1 | — | 3,8 | — |


## [576 多项式零点](questions/576.md)　·　标准答案 A

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/576.md#c01) | BBBAAAAAAAA | AAAAAAAAAAA | 8 | 11 | 3 | 4,5,6,7,8,9,10,11 | 5 | 4 | 3,6 |
| [02](questions/576.md#c02) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [03](questions/576.md#c03) | AAAABBBBBBB | AAAAAAAAAAA | 4 | 11 | 7 | — | 3 | 5 | 4 |
| [04](questions/576.md#c04) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1,2,3,4,5,6 | 1,4,5 | — | 5,6 |
| [05](questions/576.md#c05) | AAAAAABAAAA | AAAAAAAAAAA | 10 | 11 | 1 | — | — | 4,8 | — |
| [06](questions/576.md#c06) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1,2,3,4,5,6,7,8,9,10,11 | — | — | — |
| [07](questions/576.md#c07) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [08](questions/576.md#c08) | AAAAABAAAAA | AAAAAAAAAAA | 10 | 11 | 1 | — | — | 6,9 | — |
| [09](questions/576.md#c09) | AAAAAAABBBA | AAAAAAAAAAA | 8 | 11 | 3 | — | — | 5,8,11 | — |
| [10](questions/576.md#c10) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [11](questions/576.md#c11) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | 1 | — | 2,4 |
| [12](questions/576.md#c12) | CCCCCCCCCCC | BAAAAAAAAAA | 0 | 10 | 10 | 1,2,3,4,5,6,7,8,9,10,11 | 1 | — | 2 |


## [18 平行线角](questions/18.md)　·　标准答案 C

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/18.md#c01) | CCCCCCCCCCC | BBCCCCCCCCC | 11 | 9 | -2 | — | — | 3 | — |
| [02](questions/18.md#c02) | CCCCCCCCCCC | CCCCCCCCCCB | 11 | 10 | -1 | — | — | — | 11 |
| [03](questions/18.md#c03) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | 6 | 4 |
| [04](questions/18.md#c04) | BBBCCCCCCCC | CCCCCCCCCCC | 8 | 11 | 3 | — | — | 4 | — |
| [05](questions/18.md#c05) | BBBBBBBBBBB | BCCCCCCCCCC | 0 | 10 | 10 | — | — | 5,8 | — |
| [06](questions/18.md#c06) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [07](questions/18.md#c07) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [08](questions/18.md#c08) | BBBBBBBBBCC | BCCCCCCCCCC | 2 | 10 | 8 | — | — | — | 3 |
| [09](questions/18.md#c09) | CCCCCCCCCCC | BBBCCCCCCCC | 11 | 8 | -3 | — | 2 | — | 3,5,8 |
| [10](questions/18.md#c10) | CCCCCCCCCCC | CCCCCCCCCCC | 11 | 11 | 0 | — | — | — | — |
| [11](questions/18.md#c11) | BBBBBBBBBBB | CCCCCCC?CCC | 0 | 10 | 10 | — | — | — | 4 |
| [12](questions/18.md#c12) | CCCCCCCCCCC | CCCCCCB?CCC | 11 | 9 | -2 | — | — | — | 7 |


## [210 相似三角形](questions/210.md)　·　标准答案 B

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/210.md#c01) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | 1,2,3,4,5,6,7,8,9,10,11 | 1,2,4 | — | 2,3,5 |
| [02](questions/210.md#c02) | CCCCCBBBBBB | AABBBBBBB?B | 6 | 8 | 2 | 6,7,8,9,10,11 | 2 | 3,6 | 3 |
| [03](questions/210.md#c03) | BBBBBBBBBBB | DDCCCBCCDDD | 11 | 1 | -10 | — | 5,6,8 | — | 3,6,7,9 |
| [04](questions/210.md#c04) | BBBBBBBBBBB | BDBBBCCCBBB | 11 | 7 | -4 | — | 1,5,8,9 | — | 2,5,6,9,10 |
| [05](questions/210.md#c05) | AAAAAAAAAAA | BBBBBBBBBBB | 0 | 11 | 11 | — | — | — | — |
| [06](questions/210.md#c06) | CCCCCCCBBBB | DBBBDDDDDDD | 4 | 3 | -1 | 8 | 1 | 8 | 2,5 |
| [07](questions/210.md#c07) | CCCCCCCCCCC | BBCCCCBBBBB | 0 | 7 | 7 | — | 1,6,7,9 | 4 | 2,4,7,8 |
| [08](questions/210.md#c08) | BBBBBBBBBBB | DBBBABBBBBB | 11 | 9 | -2 | — | 1,3,4,5 | — | 2,4,5,6 |
| [09](questions/210.md#c09) | AAAAAAAAAAA | BBBBBBBBCBB | 0 | 10 | 10 | — | 8,9 | — | 9,10 |
| [10](questions/210.md#c10) | BBBBBBBBBBB | DDDDDDDDDDD | 11 | 0 | -11 | — | — | 7,9 | — |
| [11](questions/210.md#c11) | CCCCCCCCCCC | BBDDDBBBBBB | 0 | 8 | 8 | — | 1,2,5,6 | — | 2,3,5,6,7 |
| [12](questions/210.md#c12) | CCCCCCCCCCC | BDDDDBBBBBB | 0 | 7 | 7 | — | 1,4 | 4,11 | 2,5 |


## [597 曲线交点](questions/597.md)　·　标准答案 D

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/597.md#c01) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [02](questions/597.md#c02) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | 3 |
| [03](questions/597.md#c03) | DDBBBBBBBBB | DDDDDDDDDDD | 2 | 11 | 9 | — | — | — | — |
| [04](questions/597.md#c04) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [05](questions/597.md#c05) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | 8 |
| [06](questions/597.md#c06) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [07](questions/597.md#c07) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [08](questions/597.md#c08) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [09](questions/597.md#c09) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [10](questions/597.md#c10) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [11](questions/597.md#c11) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | — |
| [12](questions/597.md#c12) | DDDDDDDDDDD | DDDDDDDDDDD | 11 | 11 | 0 | — | — | — | 5 |


## [607 话费斜率](questions/607.md)　·　标准答案 A

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/607.md#c01) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [02](questions/607.md#c02) | ?????AAAAAA | AAAAAAAAAAA | 6 | 11 | 5 | 6,7,8,9,10,11 | — | 6 | — |
| [03](questions/607.md#c03) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | 3,10 | — | 2,4,11 |
| [04](questions/607.md#c04) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [05](questions/607.md#c05) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | 2 |
| [06](questions/607.md#c06) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1,2,3 | 2 | 4 | — |
| [07](questions/607.md#c07) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | 2 | — |
| [08](questions/607.md#c08) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | — |
| [09](questions/607.md#c09) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [10](questions/607.md#c10) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | 1 | — | — | — |
| [11](questions/607.md#c11) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [12](questions/607.md#c12) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |


## [528 单位圆](questions/528.md)　·　标准答案 E

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/528.md#c01) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [02](questions/528.md#c02) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [03](questions/528.md#c03) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [04](questions/528.md#c04) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [05](questions/528.md#c05) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [06](questions/528.md#c06) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [07](questions/528.md#c07) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | 9 | — | 10 | — |
| [08](questions/528.md#c08) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [09](questions/528.md#c09) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [10](questions/528.md#c10) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [11](questions/528.md#c11) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | — | — |
| [12](questions/528.md#c12) | EEEEEEEEEEE | EEEEEEEEEEE | 11 | 11 | 0 | — | — | 4,7 | — |


## [583 反函数](questions/583.md)　·　标准答案 A

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/583.md#c01) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [02](questions/583.md#c02) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [03](questions/583.md#c03) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [04](questions/583.md#c04) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [05](questions/583.md#c05) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [06](questions/583.md#c06) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [07](questions/583.md#c07) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [08](questions/583.md#c08) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [09](questions/583.md#c09) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | 7,9 | — |
| [10](questions/583.md#c10) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [11](questions/583.md#c11) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | — | — |
| [12](questions/583.md#c12) | AAAAAAAAAAA | AAAAAAAAAAA | 11 | 11 | 0 | — | — | 11 | — |


## [618 指数增长](questions/618.md)　·　标准答案 B

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/618.md#c01) | CCCCCCCCCCC | BBCBCCCBBBB | 0 | 7 | 7 | — | 1,2,3,4,7 | — | 2,3,4,5,8 |
| [02](questions/618.md#c02) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [03](questions/618.md#c03) | BBBBBBBBBBB | BBBBBBCBBBB | 11 | 10 | -1 | — | 6,10,11 | — | 7,11 |
| [04](questions/618.md#c04) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 1,2,10 | — | 2,3,7,11 |
| [05](questions/618.md#c05) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 1 | — | 2 |
| [06](questions/618.md#c06) | BBBBBBBBBBB | CCCBBCCCCCC | 11 | 2 | -9 | — | 1,3 | — | 2,4,6 |
| [07](questions/618.md#c07) | CCCCCCCCCCC | BBBBBBBBBBB | 0 | 11 | 11 | — | — | — | — |
| [08](questions/618.md#c08) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | 6 | 7 | 7 | 8 |
| [09](questions/618.md#c09) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [10](questions/618.md#c10) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [11](questions/618.md#c11) | BBBBBBBBBBB | BBBCCCCCCCC | 11 | 3 | -8 | — | — | — | — |
| [12](questions/618.md#c12) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 1,3 | — | 2,4 |


## [496 一一函数](questions/496.md)　·　标准答案 B

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/496.md#c01) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [02](questions/496.md#c02) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [03](questions/496.md#c03) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | 8 | — | 9 |
| [04](questions/496.md#c04) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [05](questions/496.md#c05) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [06](questions/496.md#c06) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [07](questions/496.md#c07) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | 6 |
| [08](questions/496.md#c08) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [09](questions/496.md#c09) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | 5 | — |
| [10](questions/496.md#c10) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [11](questions/496.md#c11) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [12](questions/496.md#c12) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | 7 | — | 8 | — |


## [603 骑行速度](questions/603.md)　·　标准答案 B

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/603.md#c01) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [02](questions/603.md#c02) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [03](questions/603.md#c03) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [04](questions/603.md#c04) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [05](questions/603.md#c05) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [06](questions/603.md#c06) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [07](questions/603.md#c07) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [08](questions/603.md#c08) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [09](questions/603.md#c09) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [10](questions/603.md#c10) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [11](questions/603.md#c11) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |
| [12](questions/603.md#c12) | BBBBBBBBBBB | BBBBBBBBBBB | 11 | 11 | 0 | — | — | — | — |


## [787 阴影周长](questions/787.md)　·　标准答案 D

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/787.md#c01) | DDDDDDDDDDD | CDECBCCBBBC | 11 | 1 | -10 | — | 1,2,3,4,5,6,7,8,9,10,11 | 4 | 2,3,4,5,6,7,8,9,10,11 |
| [02](questions/787.md#c02) | ACAAAAAAAAA | DCCCDDCDDBE | 0 | 5 | 5 | — | 1,2,3,4,5,6,7,8,9,10,11 | 3 | 2,3,4,5,6,7,8,9,10,11 |
| [03](questions/787.md#c03) | CCCCCCCCCCC | BABBDDCEBCD | 0 | 3 | 3 | — | 1,2,3,4,5,6,7,8,9,10,11 | — | 2,3,4,5,6,7,8,9,10,11 |
| [04](questions/787.md#c04) | DDDDDDDDDDD | CEBEDBBECBB | 11 | 1 | -10 | — | 1,2,3,4,5,6,7,8,9,10,11 | — | 2,3,4,5,6,7,8,9,10,11 |
| [05](questions/787.md#c05) | DDDDDDDDDDD | CABDACBDCDB | 11 | 3 | -8 | — | 1,2,3,4,5,6,7,8,9,10,11 | — | 2,3,4,5,6,7,8,9,10,11 |
| [06](questions/787.md#c06) | CCCCCCCDDDD | BCEDCBBBBBB | 4 | 1 | -3 | — | 1,2,3,4,5,6,7,8,9,10,11 | 8 | 2,3,4,5,6,7,8,9,10,11 |
| [07](questions/787.md#c07) | DCDDDDDEEEE | ECDCBCBCDED | 6 | 3 | -3 | 8,9,10,11 | 1,2,3,4,5,6,7,8,9,10,11 | 3,6,8 | 2,3,4,5,6,7,8,9,10,11 |
| [08](questions/787.md#c08) | CCCCCCCCCCC | CECDCEBBBDB | 0 | 2 | 2 | — | 1,2,3,4,5,6,7,8,9,10,11 | 4 | 2,3,4,5,6,7,8,9,10,11 |
| [09](questions/787.md#c09) | AEEEEAAAAAA | BAECBCCDBCC | 0 | 1 | 1 | 1,6 | 1,2,3,4,5,6,7,8,9,10,11 | 6 | 2,3,4,5,6,7,8,9,10,11 |
| [10](questions/787.md#c10) | DDDDDDDDDDD | DBCCBBDDCAB | 11 | 3 | -8 | — | 1,2,3,4,5,6,7,8,9,10,11 | — | 2,3,4,5,6,7,8,9,10,11 |
| [11](questions/787.md#c11) | CDDDDEEEEEE | DDEAEBCDDDC | 4 | 5 | 1 | 6,7,8,9,10,11 | 2,3,4,5,6,7,9,10,11 | 3,6 | 3,4,5,6,7,8,10,11 |
| [12](questions/787.md#c12) | DDBBBAAADDD | BCCCDBBBCBB | 5 | 1 | -4 | 2 | 1,2,3,4,5,6,7,8,9,10,11 | 3,6,9 | 2,3,4,5,6,7,8,9,10,11 |


## [267 圆周角](questions/267.md)　·　标准答案 C

| 链 | I 选项序列 | T 选项序列 | I 对 | T 对 | 净差 | I 收尾轮 | T 收尾轮 | I 回退轮 | T 回退轮 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [01](questions/267.md#c01) | CCCCCCCCCCC | BBBBBBBAAAB | 11 | 0 | -11 | 5,6,7,8,9,10,11 | 1,2,4,6,11 | 5 | 2,3,5,7,11 |
| [02](questions/267.md#c02) | BBBCCBBBBBB | BBBBBBBBBBB | 2 | 0 | -2 | 2,3 | 2,3,5 | 4,6 | 3,4,6,9 |
| [03](questions/267.md#c03) | CCCCCCCCCCC | BBBBBBBBBBB | 11 | 0 | -11 | 1,2,3,4,5,6,7,8,9,10,11 | 1,3,5,9,10,11 | — | 2,4,6,9,10,11 |
| [04](questions/267.md#c04) | CCCBBBBBBBB | BBBBBBBBBBB | 3 | 0 | -3 | — | 1,3,6,9,10,11 | 4,7 | 2,4,7,10,11 |
| [05](questions/267.md#c05) | BBBBBBCCCCC | BBBABBBCCCB | 5 | 3 | -2 | 2 | 1,4,7,10 | 3,7 | 2,5,8,11 |
| [06](questions/267.md#c06) | BBBBBBBBBBB | BBBCCBBBBBB | 0 | 2 | 2 | — | 1,3,6 | 7 | 2,4,6,7 |
| [07](questions/267.md#c07) | BBBBBCCCCCC | BABAAABABBB | 6 | 0 | -6 | 6,7,8,9,10,11 | 2,6 | 6 | 3,7,9 |
| [08](questions/267.md#c08) | BBBBBBBBBBB | CCCCCCCC?CC | 0 | 10 | 10 | — | — | — | — |
| [09](questions/267.md#c09) | BBBBBBBBBBB | BBBBABBBBBB | 0 | 0 | 0 | 3,4,5,6,7,8,9,10,11 | 2,5,7 | — | 3,6,8 |
| [10](questions/267.md#c10) | CCCCCCCCCCC | BBBBBCBBBBA | 11 | 1 | -10 | — | 2,4,5,6,7,9,11 | — | 3,5,6,7,8,10 |
| [11](questions/267.md#c11) | CCCCCCCBBBB | BAABBBBBBBB | 7 | 0 | -7 | — | 1,3,7 | 8 | 2,4,8 |
| [12](questions/267.md#c12) | BBBBBBBBBBB | BBBBACBBBAA | 0 | 1 | 1 | — | 3,5,6,8 | — | 4,6,7,9 |

