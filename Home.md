Welcome to the vectorDB_awesome wiki!

# 1.Scenarios
## 1.1 NLP
## 1.2 IMage Search
details:[image search](https://github.com/wisehead/vectorDB_awesome/wiki/1.2-Image-Search)

# 2. Vector DB Design
在搜索引擎内部，主要考虑向量空间上的操作，包括向量的存储、距离的计算、搜索过程的优化。由于映射过程完全透明，搜索引擎不依赖“映射语义”（如文本搜索中某个词会被映射至某个维度）对搜索过程进行优化。所采用的思路是直接基于“相似性语义”构建索引系统。以向量间的两两“距离”作为度量，搜索引擎将向量按聚类或图组织成索引。相应的搜索过程对应着聚类的部分遍历或图的部分遍历。


# 3.vectorDB Competition
## 3.1 milvus
### (1)Design
### (2)Code Review

## 3.2.weaviate
https://www.youtube.com/watch?v=YkK5IKgxp-c

## 3.3.Elastic Search + vector

## 3.4 Jina

# 4. Transformers & AI backgroud
## 4.1 Text Search/NLP
* FastText
* TF-IDF

## 4.2 neural networks embeddings
* Transformers
* ResNet(for image)

# 100. Questions
* (1) vector search engine vs vector database？
* (2) neural networks 
* (3) embeddings
* (4) Spark、Pytorch、Tensorflow、Keras