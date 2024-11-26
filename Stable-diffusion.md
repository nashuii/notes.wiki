# 项目迁移
### 模型
1.如果应用了模型缓存，把项目迁移到其他机器后，api无法自动切换模型（原因不详）

解决方案1：在webui页面手动加载所需模型。

2.切换模型导致的内存泄露问题

安装```apt install libgoogle-perftools-dev```

3.报错:```modules.devices.NansException: A tensor with all NaNs was produced in Unet. This could be either because there's not enough precision to represent the picture```

解决方案1：添加参数```--no-half-vae```
### 依赖
1. cu118相关包安装：`pip install torch -i https://download.pytorch.org/whl/cu118`