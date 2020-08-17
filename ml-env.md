# 机器学习环境安装

## 安装 Anaconda，配置源

- 安装包下载: https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-2020.07-Linux-x86_64.sh
- 配置源(修改 `$CONDA_PREFIX/condarc`): https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/
- 配置 PyPI (修改 `/etc/pip.conf`): https://mirrors.tuna.tsinghua.edu.cn/help/pypi/

Anaconda (即`$CONDA_PREFIX`) 安装路径默认安装到 `/opt/conda`,
新用户首次登录执行 `$CONDA_PREFIX/bin/conda init` 初始化并按提示操作。

Notes: 强烈建议将机器学习环境安装到不同于 base 的 conda env.

### 切换 conda 环境

`$ conda activate <env-name>`

## 安装 tensorflow

官网: https://www.tensorflow.org/install

Anaconda 用户手册: https://docs.anaconda.com/anaconda/user-guide/tasks/tensorflow/

```bash
# cpu
$ conda install tensorflow

# gpu
$ conda install tensorflow-gpu cudatoolkit=10.1
```

## 安装 pytorch

官网: https://pytorch.org/

```bash
# cpu
$ conda install pytorch torchvision cpuonly -c pytorch

# gpu
$ conda install pytorch torchvision cudatoolkit=10.1 -c pytorch
```

## 安装其他组件

`$ conda install numpy pandas`
