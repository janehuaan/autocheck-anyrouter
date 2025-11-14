# AnyRouter 项目依赖安装计划

## 项目分析

### 项目类型
AnyRouter 多账号自动签到脚本 - 一个用于自动化签到的 Python 项目

### 技术栈
- **Python**: 3.11+ (项目要求)
- **包管理器**: uv (现代 Python 包管理工具)
- **主要框架/库**:
  - `httpx[http2]`: HTTP 客户端，支持 HTTP/2
  - `playwright`: 浏览器自动化，用于 WAF 绕过
  - `python-dotenv`: 环境变量管理

### 项目结构
```
anyrouter-check-in-main/
├── checkin.py              # 主签到脚本
├── pyproject.toml          # 项目配置和依赖定义
├── uv.lock                 # 依赖锁定文件
├── .env.example            # 环境变量示例
├── utils/
│   ├── config.py           # 配置管理
│   └── notify.py           # 通知功能
└── tests/                  # 测试文件
```

## 依赖安装计划

### 阶段 1: 验证环境
- 检查 Python 版本 (需要 3.11+)
- 检查 uv 包管理器是否可用

### 阶段 2: 安装生产依赖
使用 `uv sync` 安装 pyproject.toml 中定义的生产依赖：
- `httpx[http2]>=0.24.0` - HTTP 客户端，支持 HTTP/2
- `playwright>=1.40.0` - 浏览器自动化
- `python-dotenv>=1.0.0` - 环境变量管理

### 阶段 3: 安装开发依赖
使用 `uv sync --dev` 安装开发环境依赖：
- `pytest>=7.4.0` - 测试框架
- `pytest-mock>=3.11.1` - 测试模拟
- `pytest-cov>=4.1.0` - 测试覆盖率
- `ruff>=0.1.0` - 代码格式化和检查
- `pre-commit>=3.0.0` - Git 钩子管理

### 阶段 4: 安装 Playwright 浏览器
使用 `uv run playwright install chromium` 安装 Chromium 浏览器，用于：
- WAF cookies 获取
- 绕过反爬虫机制
- 模拟真实浏览器行为

### 阶段 5: 验证安装
- 检查依赖是否正确安装
- 验证 Playwright 浏览器是否可用
- 确认项目可以正常导入和运行

## 执行步骤

```bash
# 1. 安装所有依赖（生产 + 开发）
uv sync --dev

# 2. 安装 Playwright 浏览器
uv run playwright install chromium

# 3. 验证安装（可选）
uv run python -c "import httpx, playwright, dotenv; print('All dependencies installed successfully')"
```

## 预期结果

安装完成后，项目将具备：
- ✅ 完整的 Python 运行环境
- ✅ 所有必要的生产依赖
- ✅ 开发和测试工具
- ✅ Playwright 浏览器支持
- ✅ 可以运行签到脚本和测试

## 注意事项

1. **Python 版本要求**: 确保使用 Python 3.11 或更高版本
2. **uv 工具**: 项目使用 uv 作为包管理器，比传统的 pip 更快更可靠
3. **Playwright 浏览器**: Chromium 浏览器下载可能需要一些时间，取决于网络状况
4. **环境配置**: 安装完成后需要配置 `.env` 文件才能正常使用签到功能

## 后续配置

依赖安装完成后，用户还需要：
1. 复制 `.env.example` 为 `.env`
2. 配置 `ANYROUTER_ACCOUNTS` 环境变量
3. 可选配置通知相关环境变量