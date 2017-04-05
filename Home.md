# PKUGCM Wiki

## 1. Development Framework

**PKUGCM** （**P**e**k**ing **U**niversity **G**eneral **C**irculation **M**odel） 是北京大学物理学院大气与海洋科学系气候组发展的大气环流模式。该模式代码是从德国汉堡大学PUMA动力框架fork而来，我们在此基础上推进两大类改进：第一类改进是针对科学研究的，以增加基础性物理模块为主，由第一工作组（Working Group I）推进；第二类改进是针对代码优化的，以不断提高并行计算效率为主，由第二工作组（Working Group II）推进。

PKUGCM 的设计初衷来自3个基本准则：

1. 人群： 适合独立科学家使用。 基本硬件条件： 一台PC或再加一块GPU卡； GNU的编译器； 完善的文档。 我们相信大学中的科学家，即使没有大型cluster资源、即使不参加IPCC级别的大型国际合作，也应该有适合做基础科学研究的模式。
2. 领域： 100万年以来的地球古气候； 对流层与平流层； 大气的大尺度动力学问题； 理想试验。
3. 计算： 速度达到可模拟 (100-1000)years/day。 我们努力推动OpenMP与GPU的并行计算技术。

下面列出当前计划内的发展点：

### 1.1 Working Group I

第一工作组（WG1）是科学导向组。

### 1.2 Working Group II

第二工作组（WG2)是计算导向组。