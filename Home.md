# 基础环境准备
## 安装python


## 更新n卡驱动
https://www.nvidia.cn/geforce/drivers/

## 安装n卡驱动对应cuda
https://developer.nvidia.com/cuda-downloads

## 安装pytorch
https://pytorch.org/get-started/locally/

# 问题
### pytorch安装检测
```py
import torch  
  
if torch.cuda.is_available():  
    print("CUDA is available.")  
else:  
    print("CUDA is not available.")
```

### 如仍未运行起来
可以通过    python   ./webui.py   单独运行界面文件，或者安装streamlit,然后  streamlit run webui.py运行界面文件
