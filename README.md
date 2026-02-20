### 阶段一：基础准备 

在写任何 AI 代码之前，我们必须先准备好开发环境。今天我们的目标是：**创建一个独立的大模型开发虚拟环境，并掌握如何安全地管理密码/API Key。**

> **一句话定义**：虚拟环境是一个独立的代码运行空间，不同环境里的库互不干扰。
> **生活化类比**：就像你家里的不同房间（厨房做饭、卧室睡觉），虚拟环境让你的不同项目拥有自己独立的“工具箱”，不会因为工具版本不同而“打架”。
> **在大模型开发中的具体作用**：大模型开发依赖很多更新极快的包（如 `openai`, `langchain`）。为它建一个专属环境，能保证后续开发不出现莫名其妙的冲突报错。

#### 第一步：配置 Conda 虚拟环境

请在你的 Windows 11 电脑上，点击左下角的开始菜单，搜索并打开 **Anaconda Prompt**（注意不是普通的 CMD ），然后依次运行以下命令：

```powershell
# 1. 创建一个名为 llm_env 的专属虚拟环境，指定 Python 3.10 版本（AI开发最稳定的版本之一）
conda create -n llm_env python=3.10 -y

# 2. 激活这个刚刚创建的环境（你会看到命令行最前面的括号变成了 (llm_env)）
conda activate llm_env

# 3. 安装大模型开发最基础的环境变量管理包 python-dotenv
# 优先使用 conda 安装
conda install -c conda-forge python-dotenv -y

# 4. 安装调用大模型最常用的 openai 库
# 因为 openai 库更新非常快，conda 仓库有时跟不上，所以这里我们用 pip 安装
pip install openai

```

> **可能遇到的报错**：如果提示 `conda: command not found`，说明 Anaconda 没有正确安装或没有加入系统环境变量。不用慌，你可以直接在开始菜单里找 Anaconda Prompt 来运行。

#### 第二步：环境变量管理

在大模型开发中，我们必须要用到 API Key（可以理解为大模型公司发给你的提款密码）。**千万不能把 API Key 直接写在代码里**，否则一旦代码发给别人，你的钱可能就被刷光了。

我们用 `.env` 文件来解决这个问题。请在你喜欢的地方（比如 `D:\LLM_Projects`）新建一个文件夹，并在里面新建两个文件：

**1. 新建文件名为 `.env` （注意前面有个点，没有后缀名）**，用记事本打开，写入：

```text
# 这是你的环境变量文件，专门用来存密码
MY_SECRET_KEY=hello_llm_world_2026

```

**2. 新建一个 Python 文件 `test_env.py**`，写入以下测试代码：

```python
# 这段代码用来测试我们是否能成功读取隐藏在 .env 文件中的密码
import os
# 导入我们刚刚安装的 python-dotenv 库
from dotenv import load_dotenv

# 1. 加载当前目录下的 .env 文件
# 为什么要这样做？因为这样密码就不会暴露在这段代码里了
load_dotenv() 

# 2. 从系统的环境变量中获取我们刚才设置的密码
my_key = os.getenv("MY_SECRET_KEY")

# 3. 打印出来看看是否成功
print("=== 测试开始 ===")
print(f"成功读取到的密钥是: {my_key}")

if my_key == "hello_llm_world_2026":
    print("恭喜！你的大模型基础环境配置成功！")
else:
    print("好像哪里不对，检查一下 .env 文件和代码是否在同一个文件夹下哦。")

```

**预期输出**：
在 Anaconda Prompt 中，使用 `cd` 命令进入你的文件夹路径（例如 `cd D:\LLM_Projects`），然后运行 `python test_env.py`，你应该能看到：

```text
=== 测试开始 ===
成功读取到的密钥是: hello_llm_world_2026
恭喜！你的大模型基础环境配置成功！

```
