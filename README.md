# Simple RAG test

## Setup

### 0. Install Docker

### 1. Install NVIDIA Container Toolkit in WSL2
In order to use GPU in docker container, install NVIDIA Container Toolkit in WSL2. If you don't use GPU, skip this section.
(This document describes how to install into WSL2 in Windows with NVIDIA GPU. If you use other OS or GPU, please search documents.)

1. Check whether you installed 'nvidia-smi'.
```
$ ls -lt /usr/lib/wsl/lib/
...
......... nvidia-smi...
...

$ nvidia-smi
Tue Nov 12 22:20:39 2024
+-----------------------------------------------------------------------------------------+
...........
```
If you don't have, install driver for Windows WSL2 from [this](https://www.nvidia.com/ja-jp/drivers/).

2. Install NVIDIA Container Toolkit.
Please install according to [this NVIDIA document](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
```
$ curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
    | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
$ curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
    | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
    | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
$ sudo apt-get update
$ sudo apt-get install -y nvidia-container-toolkit
$ sudo systemctl restart docker
```





### 1. Create a docker image
```
$ docker build -t rag_image .
```

### 2. Run and enter the docker container
```
$ docker run --name rag_container -v "$PWD"/src:/home/rag/src -it rag_image
```

After you exited and container has stopped, you restart the container with below commands.
```
$ docker start -i rag_container
```

## Run
### 1. Run sample 'chroma' script
https://docs.trychroma.com/getting-started

```
$ /home/rag/src
$ python chroma_sample.py
{'data': None,
 'distances': [[1.1462137699127197, 1.3015384674072266]],
 'documents': [['This is a document about oranges',
                'This is a document about pineapple']],
 'embeddings': None,
 'ids': [['id2', 'id1']],
 'included': [<IncludeEnum.distances: 'distances'>,
              <IncludeEnum.documents: 'documents'>,
              <IncludeEnum.metadatas: 'metadatas'>],
 'metadatas': [[None, None]],
 'uris': None}
```
