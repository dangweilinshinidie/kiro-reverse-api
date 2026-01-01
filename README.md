# Kiro逆向API

一个统一的AI模型提供商管理控制台，支持多种AI服务的接入和管理。

## 功能特性

- 🚀 **多提供商支持**: 支持Claude、Gemini、OpenAI、Qwen等多种AI模型提供商
- 🔄 **协议转换**: 支持OpenAI协议调用Claude模型，或Claude协议调用OpenAI模型
- 🎯 **路径路由**: 通过不同URL路径访问不同的AI模型提供商
- 🔐 **OAuth认证**: 支持多种OAuth认证方式，突破使用限制
- 📊 **实时监控**: 提供商健康状态监控和用量统计
- 🌐 **Web管理界面**: 直观的Web控制台，支持中英文切换
- ⚡ **负载均衡**: 智能的提供商池管理和故障转移

## 支持的提供商

- **Claude Kiro OAuth**: 通过OAuth认证使用Claude服务
- **Gemini CLI OAuth**: Google Gemini官方OAuth认证
- **Gemini Antigravity**: Gemini实验性接口
- **OpenAI Custom**: 自定义OpenAI API
- **Qwen OAuth**: 通义千问OAuth认证

## 快速开始

### 安装依赖

```bash
npm install
```

### 配置文件

复制示例配置文件：

```bash
cp configs/config.json.example configs/config.json
cp configs/provider_pools.json.example configs/provider_pools.json
```

### 启动服务

```bash
node src/api-server.js
```

服务将在 `http://localhost:3000` 启动。

### 访问管理界面

打开浏览器访问 `http://localhost:3000` 进入管理控制台。

## 路径路由示例

### Claude Kiro OAuth
```bash
# OpenAI协议格式
curl http://localhost:3000/claude-kiro-oauth/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 1000
  }'

# Claude协议格式
curl http://localhost:3000/claude-kiro-oauth/v1/messages \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

## 配置说明

### 基础配置

在 `configs/config.json` 中配置基本参数：

```json
{
  "REQUIRED_API_KEY": "your-api-key",
  "SERVER_PORT": 3000,
  "HOST": "127.0.0.1",
  "MODEL_PROVIDER": "claude-kiro-oauth"
}
```

### 提供商池配置

在 `configs/provider_pools.json` 中配置多个提供商实例：

```json
{
  "claude-kiro-oauth": [
    {
      "uuid": "provider-1",
      "KIRO_OAUTH_CREDS_FILE_PATH": "configs/kiro/auth-token-1.json",
      "isHealthy": true,
      "checkHealth": true
    }
  ]
}
```

## OAuth认证

### Claude Kiro OAuth

1. 在管理界面中选择"Claude Kiro OAuth"
2. 点击"生成授权"按钮
3. 选择认证方式（Google、GitHub、AWS Builder ID）
4. 完成OAuth流程，系统会自动保存凭据文件

### Gemini OAuth

1. 在管理界面中选择"Gemini CLI OAuth"
2. 点击"生成授权"按钮
3. 使用Google账号完成OAuth认证
4. 系统会自动保存凭据文件

## 健康检查

系统会自动监控提供商的健康状态：

- ✅ **健康**: 提供商正常工作
- ❌ **异常**: 提供商出现错误
- 🚫 **禁用**: 手动禁用的提供商

## API端点

### 健康检查
```
GET /health
```

### 提供商状态
```
GET /provider_health?provider=claude-kiro-oauth
```

### 管理API
```
GET /api/config          # 获取配置
POST /api/config         # 更新配置
GET /api/providers       # 获取提供商列表
GET /api/usage          # 获取用量信息
```

## 开发

### 运行测试

```bash
npm test
```

### 测试覆盖率

```bash
npm run test:coverage
```

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request！

## 支持

如果这个项目对你有帮助，请考虑给个Star ⭐