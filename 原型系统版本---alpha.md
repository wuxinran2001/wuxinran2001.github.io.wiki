# kspAlgorithm

## 功能实现
### 0. kspAlgo : 高效实现ksp算法

### 1. run.py : 生成路网的Graph模型
* node为车站, 通过行车区间,换乘关联
* edge为全天两站间耗时的期望


### 2. kpath.py : kspAlgo模块标记ksp结果(多线程并行处理)
* 为换乘次数增加惩罚 += (3*count-1)*trans_weight
* 为候选k短路路径按阈值 min(costs[0]*(1+m), costs[0]+u) 过滤
* 结果dumps到output.dat

### 3. update_redis.py
* ksp结果从output.dat导出到redis-server

### 4. clearPath.py 利用每日AFC数据，清分配流(多线程并行处理)
* AFC进出站记录读取redis-server中ksp方案
* 进行清分
* 清分结果配流
* 汇总配流结果

## 结果抽样
