# 说明[Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat)说明
https://github.com/chatchat-space/Langchain-Chatchat/wiki/%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2#docker-%E9%83%A8%E7%BD%B2

# 基础环境准备
## 安装python


## 更新n卡驱动
https://www.nvidia.cn/geforce/drivers/

```bash
# 查看版本：
nvidia-smi
```
## 安装n卡驱动对应cuda
https://developer.nvidia.com/cuda-downloads
```bash
# 查看cuda Toolkit版本
nvcc -V

```

## 安装pytorch
https://pytorch.org/get-started/locally/  
**注意：官方最新版本pyTorch可能不兼容，最好用稍老一点的pyTorch**
```bash 
# 示例conda安装CUDA 12.1对应的低版本pyTorch
conda install pytorch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 pytorch-cuda=12.1 -c pytorch -c nvidia
# 示例pip安装CUDA 12.1对应的低版本pyTorch
pip install torch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 --index-url https://download.pytorch.org/whl/cu121

# 卸载pyTorch
pip uninstall torch torchvision torchaudio 
```
# docker中运行
> https://github.com/chatchat-space/Langchain-Chatchat/blob/master/docs/install/README_docker.md#2-%E5%AE%89%E8%A3%85-nvidia-container-toolkit
## 安装docker显卡连接工具包
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
```bash
# linux下查看nvidia-container-toolkit的版本
nvidia-ctk --version
## NVIDIA Container Toolkit CLI version 1.16.1
```
## 添加docker配置
```json
"runtimes": {
    "nvidia": {
      "args": [],
      "path": "nvidia-container-runtime"
    }
  }
```
![image](https://github.com/user-attachments/assets/74b76ffd-c0b4-4a34-9fef-80416e1dcb4c)

# 问题
### pytorch安装检测
```py
import torch  

print(torch.__version__)
if torch.cuda.is_available():  
    print("CUDA is available.")  
else:  
    print("CUDA is not available.")
```

### 关于 ModuleNotFoundError: No module named 'pwd'

首先，创建 pwd.py 文件，内容如下
```pwd.py
from os import * 
from pwd import * 

def get_username():
    return getpwuid(getuid())[0]
```
然后，将 pwd.py 文件拷贝到 Python安装路径/Lib/ 下，  
也可能是这个位置（Lib那个目录，可能不一样）：
> https://blog.csdn.net/good_good_study5/article/details/136977435
![image](https://github.com/user-attachments/assets/6b9f19ac-b342-4cea-a35a-39721194915d)


### 如仍未运行起来
可以通过    python   ./webui.py   单独运行界面文件，或者安装streamlit,然后  streamlit run webui.py运行界面文件

### docker移动虚拟盘文件
https://www.cnblogs.com/aquester/p/18192081
