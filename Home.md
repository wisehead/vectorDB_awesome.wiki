Welcome to the vectorDB_awesome wiki!

# 1.Scenarios
## 1.1 NLP
## 1.2 IMage Search
details:[image search](https://github.com/wisehead/vectorDB_awesome/wiki/1.2-Image-Search)


# 2. Vector DB Design
Design Wiki: [Design Doc](https://github.com/wisehead/vectorDB_awesome/wiki/2.Vector-DB-Design)


# 3. embeddings & AI backgroud
## 3.1 Text Search/NLP
* Bert
* FastText
* TF-IDF

## 3.2 Image
* VGG 
* ResNet(for image)
* CNN

## 3.3 Graph
* PinSage

## 3.4 Vedio
## 3.5 Audio
* LSTM
* PANNs
* GMM/HMM

## 3.6 Multi-Model
* TIRG（Text Image Residual Gating）
* LSTM （Long Short Term Memory networks）
* CNN

# 4.vectorDB Competition
## 4.1 milvus
### (1) Design Doc
https://github.com/wisehead/vectorDB_awesome/wiki/3.1-milvus
### (2)Code Review

## 4.2.weaviate
https://www.youtube.com/watch?v=YkK5IKgxp-c
code: https://github.com/semi-technologies/weaviate

## 4.3.Elastic Search + vector

## 4.4 Jina

## 4.5 vearch
https://github.com/vearch/vearch

## 4.6 comparision
| database | algorithm | distributed | interface | cloud native | languages | open source| advantage | disadvantage |
| :-----| ----: | :----: |:-----| ----: | :----: |:----: |:----: |:----: |
| - | - | - | - | -| - |- |- |- |
| milvus | FAISS  | yes | REST API, SDK | milvus2.0 supports | go/c++ | https://github.com/milvus-io/milvus |- | - |
| vearch | FAISS | yes | REST API, python SDK | no | go/c++ | https://github.com/vearch/vearch |- | - |
| ZSearch+Proxima| HNSW、SPTAG、ONNG | yes | integrated with Elastic Search | no | - | no |- |- |
| pinecone | KNN, ANN,cosine (default), dot product and Euclidean | yes |REST API，filter | no | - |no |- |- |
| Weaviate | HNSW,ANN | no(??) |GraphQL | no(??) | go |https://github.com/semi-technologies/weaviate |- |- |
| Qdrant | HNSW | no |Rest API | no | Rust |https://github.com/qdrant/qdrant |- |- |
| Vald | ANN/NGT | yes |RPC | yes | go |https://github.com/vdaas/vald |- |- |
| Vespa | HNSW | yes |REST API | no | java/c++ |https://github.com/vespa-engine/vespa |supports both regular text search and fast approximate vector search (ANN) |- |
| GSI APU Board for Elasticsearch and OpenSearch | Hamming Space Locality Preserving Neural Hashing. | no | hardware APIs | - | - |no |Vector search hardware backend for your Elasticsearch / OpenSearch |It is offered as an on-prem APU board |

# 100. Questions
* (1) vector search engine vs vector database？
* (2) neural networks 
* (3) embeddings
* (4) Spark
* (5) Pytorch、Tensorflow、Keras
* (6) Flink
* (7) kubernets, Cloud Native
* (8) hadoop, HBase, HDFS
* (9) Pulsar
* (10) Kafka
* (11) ES
* (12) solr