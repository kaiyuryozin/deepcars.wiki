Welcome to the deepcars wiki!

# Setting Up Docker and TensorFlow for Linux

## Installing Docker
* Dockerのインストール

* あなたのディストリビューションのための[ここ](https://docs.docker.com/engine/installation/linux/)の指示に従ってください
* ターミナルを開いて、ドッカーのhello-worldイメージを実行する
```
docker run hello-world
```
## Installing TensorFlow
* TensorFlowのインストール

ターミナルを開く
テンソルフロードッカーimageをPULL：
```
docker pull tensorflow/tensorflow
```
Docker TensorFlowイメージの実行：
```
docker run -it -p 8888:8888 tensorflow/tensorflow
```

![](https://blog-imgs-123.fc2.com/k/a/i/kaiyuryozin/20181025161327309.png)

JupyterログイントークンでURLを端末からコピーし、ウェブブラウザでページにアクセスできた場合は、DockerとTensorFlowが正しくインストールされています。

## Getting the TensorFlow Tutorials