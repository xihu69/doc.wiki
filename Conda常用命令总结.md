Conda常用命令总结 
 
创建新的虚拟环境并设置Python版本 
 
```bash 
conda create --name myenv python=3.8 
```
 
激活环境 
 
```bash 
conda activate myenv
```
 
关闭/退出环境 
 
```bash 
conda deactivate 
```
 
当为环境添加依赖时，先激活环境，然后使用pip下载 
 
```bash 
conda activate myenv
pip install package_name 
```
 
查看当前环境下所安装的依赖 
 
```bash 
conda list 
```
 
查看所有虚拟环境 
 
```bash 
conda env list 
```
 
查看特定环境的详细信息 
 
```bash 
conda info -e 
```
 
检验conda/查看conda版本 
 
```bash 
conda --version 
```
 
删除虚拟环境 
 
```bash 
conda remove -n myenv --all 
```
 
删除环境中某个依赖 
 
```bash 
conda remove --name myenv package_name 
```
 
更新conda 
 
```bash 
conda update conda 
```
 
以上是Conda的一些常用命令，希望对您有所帮助。如果您还有其他疑问，欢迎继续咨询。  