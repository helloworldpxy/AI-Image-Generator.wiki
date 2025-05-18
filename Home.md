Welcome to the AI-Image-Generator wiki!

# AI Image Generator Wiki


欢迎来到 **AI 图片生成工具** 的官方Wiki！这里是您掌握工具使用、开发集成与高级功能的终极指南。

---

## 🏁 快速导航

| 板块 | 简介 |
|------|------|
| [🚀 快速开始](#-快速开始) | 5分钟上手基础操作 |
| [🎯 核心功能](#-核心功能) | 查看完整功能清单 |
| [🔧 开发者指南](#-开发者指南) | API集成与二次开发 |
| [📚 文档中心](#-文档中心) | 技术细节与高级配置 |
| [❓ 常见问题](#-常见问题) | 故障排查与技巧合集 |

---

## 🚀 快速开始

### 三步极简操作
1. **下载程序**  
   [前往Release页面](https://github.com/helloworldpxy/AI-Image-Generator/releases) 获取最新版exe文件

2. **基础工作流**  
   ```text
   上传图片 → 输入风格描述 → 生成 → 预览 → 保存
   ```

3. **首次运行建议**  
   - 允许程序通过防火墙  
   - 确保系统时间准确（影响API认证）

[📥 详细安装指南 >](None)

---

## 🎯 核心功能

### 用户功能矩阵
| 功能 | v1.0 | v2.0 | 
|------|------|------|
| 本地图片上传 | ✔️ | ✔️（增强校验） |
| 多风格生成 | ✔️ | ✔️（支持连续创作） |
| 高清预览 | 200x200 | 300x300 |
| 智能错误处理 | ❌ | ✔️（多种错误类型识别） |
| 批量操作 | ❌ | 即将推出 |

### 技术特性
- **AI引擎**：Midjourney Imagine API v3.1
- **传输协议**：HTTPS + 动态会话加密
- **兼容格式**：PNG/JPG/JPEG（最大5MB）
- **渲染技术**：Qt5硬件加速

[🔍 功能详解 >](docs/Features.md)

---

## 🔧 开发者指南

### API集成示例
```python
import requests

url = "https://api.zhishuyun.com/midjourney/imagine?token=22b91a38cb874299bcd9ac9b1cf949eb"

headers = {
    "accept": "application/json",
    "content-type": "application/json"
}

payload = {
    "timeout": 480,
    "action": "generate",
    "prompt": "修改图像为xx风格",
    "image_id": "none",
    "callback_url": "none",
    "translation": True
}

response = requests.post(url, json=payload, headers=headers)
print(response.text)
```

### 二次开发准备
1. 克隆仓库  
   ```bash
   git clone https://github.com/helloworldpxy/AI-Image-Generator.git
   ```
2. 环境配置  
   ```bash
   conda create -n AI-Image-Generator python=3.9
   pip install pyqt5 requests
   ```
   
[🛠️ 完整开发文档 >](https://github.com/helloworldpxy/AI-Image-Generator/blob/main/README.md)

---

## 📚 文档中心
None

### 更新日志
- **v2.0** (2025-05-19)  
  - 增强图片处理 
  - 强化错误处理
  - 状态实时反馈
  - 智能路径保存

[📃 文档贡献指南 >](None)

---

## ❓ 常见问题

### 高频问题
**Q：生成的图片出现扭曲变形**  
A：请检查原始图片是否包含EXIF旋转信息，建议先用图片编辑器标准化方向

**Q：提示"API配额不足"错误**  
A：免费账户限3次调用，可登录知数云官网获得更多调用次数

**Q：能否在Linux/MacOS运行**  
A：当前仅支持Windows，跨平台版本正在开发中（预计Q2 2024）

---

## 🌍 社区支持

### 贡献指南
欢迎通过以下方式参与项目：
- 提交PR修复BUG
- 翻译多语言文档
- 创作教程视频

---

> 📌 **提示**：本Wiki持续更新，建议收藏 [https://github.com/helloworldpxy/AI-Image-Generator/wiki/](https://github.com/helloworldpxy/AI-Image-Generator/wiki/) 获取最新信息