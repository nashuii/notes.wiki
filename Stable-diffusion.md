# 项目迁移
### 模型
1. 如果应用了模型缓存，把项目迁移到其他机器后，api无法自动切换模型（原因不详）
解决方案一：在webui页面手动加载所需模型。
### 依赖
1. cu118相关包安装：`pip install torch -i https://download.pytorch.org/whl/cu118`