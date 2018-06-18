Welcome to the cgs_lda wiki!

## 简介

cgs_lda 是在Graphlite上对基于 Collapsed Gibbs Sampler (CGS) 的 Latent * Dirichlet Allocation (LDA) 模型的实现.

原理可以参考

Griffiths, Thomas L.; Steyvers, Mark (April 6, 2004). "Finding scientific topics". Proceedings of the National Academy of Sciences. 101 (Suppl. 1): 5228–5235.

Blei, David M.; Ng, Andrew Y.; Jordan, Michael I (January 2003). Lafferty, John, ed. "Latent Dirichlet Allocation". Journal of Machine Learning Research. 3 (4–5): pp.

## 数据集

使用的原始数据集是  [Bag of words Data Set](http://archive.ics.uci.edu/ml/datasets/Bag+of+Words)

对数据集进行了整理和分割 [Divide Data](https://github.com/suxi1314/cgs_lda/issues/1)

分割后的数据集形式如下：

        2 5 3
        4
        0 5 1
        0 6 1
        4 5 1
        4 6 1

第一行： 该worker的节点数 总的doc数NDOCS 总的word数NWORDS （节点编号小于NDOCS的是doc, 大于等于NDOCS的是word）

第二行： 边数

第三行： 连续的doc编号 连续的word编号 word在doc中出现的次数  （表示word指向doc或doc指向word的一条边）


## 主要思路

### 图

关于图的纠结见  [Load Graph](https://github.com/suxi1314/cgs_lda/issues/3)

节点有两种类型，word节点和doc节点

节点保持该word或者doc分配到每个topic的次数

边是从word指向doc或从doc指向word的

从word指向doc的边保存该word在该doc上出现的每一次，在最近的一个超步上被分配到的topic

### 采样过程

图解见  [Gibbs Sampling](https://github.com/suxi1314/cgs_lda/issues/4)

把每一轮采样分成两个超步完成：

**偶数超步**

word节点对全局的topic出现次数、该word上topic出现次数以及邻居doc上的topic出现次数进行 Gibbs采样

使用采样结果的多项分布得到新的topic分配，并更新自己存储的在该word上的topic分配。

把新的分配写入边的数据，并发送一份副本给通过这个边连接的doc节点

**奇数超步**

doc节点收到来自word节点的新的topic分配，并更新自己存储的在该doc上的topic分配。

把更新后的doc节点上的topic分配发送给所有邻居word节点

**统计**

由于是两个超步完成一轮采样， 所以这里只在奇数超步中调用Aggregator

主要统计两个量：

global_topic_count[NTOPICS] (每个topic在所有节点上出现的次数之和)

likelihood (似然度 lik_words_given_topic + lik_topic)

## 使用指南

### 安装

**install java and hadoop**

[hadoop](https://www.tuicool.com/articles/QvYVju)

[hadoop](https://tecadmin.net/setup-hadoop-2-4-single-node-cluster-on-linux/)

**install boost**

[boost](https://stackoverflow.com/questions/12578499/how-to-install-boost-on-ubuntu)

**install protobuf-c**

[protobuf](https://stackoverflow.com/questions/15942535/how-to-install-lprotobuf-c-in-ubuntu-for-c-language)

**install graphlite**

[GraphLite](https://github.com/schencoding/GraphLite)

### 使用

把src/cgs_lda.cc 和 src/Makefile 文件放在GraphLite/example/

lda-input 放在 Graphlite/

执行如下操作

`. bin/setenv`
`cd engine`
`make`
`cd example`
`make`
`cd ../`
`start-graphlite example/cgs_lda.so lda-input/doc_word_count_8w lda-output/doc_word_count`

在 GraphLite/lda-output/ 查看结果

## 测试结果

测试结果见 [lda-out](https://github.com/suxi1314/cgs_lda/tree/master/lda-output) 

以及 [WorkerOut](https://github.com/suxi1314/cgs_lda/tree/master/WorkerOut)

目前可以看到，800个超步后， doc矩阵仍然是密集的， word矩阵是理想的稀疏矩阵

likelihood越来越大，这是个糟糕的状况

造成这种情况的可能原因是

**NTOPICS 取了10而不是50**

详见 [一个超步内发送消息量过大导致阻塞](https://github.com/suxi1314/cgs_lda/issues/7)

**doc_topic_count不是所有邻居并发操作**

详见 [https://github.com/suxi1314/cgs_lda/issues/6](word节点上的Gibbs采样存在的并发问题 )