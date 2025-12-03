# AI智能对话机器人

一个基于大语言模型的智能对话机器人系统，支持多种AI模型接入，可部署到网页、微信公众号、企业微信、钉钉、飞书等多个平台，具备文本、语音、图像等多模态交互能力。

## 功能特性

- **多平台接入**：支持网页、微信公众号、企业微信应用、飞书、钉钉等多种部署方式
- **多模型支持**：兼容 OpenAI、Claude、Gemini、DeepSeek、通义千问、文心一言、讯飞星火、ChatGLM、MiniMax 等多种大语言模型
- **多模态交互**：支持文本对话、语音识别与合成、图片生成与识别
- **会话记忆**：支持多轮对话上下文记忆，可配置会话过期时间
- **插件扩展**：支持自定义插件，实现角色切换、敏感词过滤、文档总结等扩展功能
- **灵活配置**：支持私聊/群聊触发词配置、白名单管理、限流控制等

## 环境要求

- Python 3.7+ (推荐 3.9)
- 支持 Linux、macOS、Windows 系统
- 需要配置对应AI模型的API密钥

## 快速开始

### 1. 安装依赖

克隆项目到本地：

```bash
git clone <your-repo-url>
cd <project-name>
```

安装核心依赖：

```bash
pip3 install -r requirements.txt
```

安装可选依赖（推荐）：

```bash
pip3 install -r requirements-optional.txt
```

### 2. 配置文件

复制配置模板并创建配置文件：

```bash
cp config-template.json config.json
```

编辑 `config.json` 文件，配置必要的参数：

```json
{
  "channel_type": "web",
  "model": "gpt-4o-mini",
  "open_ai_api_key": "YOUR_API_KEY",
  "open_ai_api_base": "https://api.openai.com/v1",
  "proxy": "",
  "single_chat_prefix": ["bot", "@bot"],
  "single_chat_reply_prefix": "[bot] ",
  "group_chat_prefix": ["@bot"],
  "group_name_white_list": ["测试群"],
  "conversation_max_tokens": 2500,
  "character_desc": "你是基于大语言模型的AI智能助手，旨在回答并解决人们的任何问题。"
}
```

**主要配置项说明：**

- `channel_type`: 接入渠道类型，可选 `web`、`terminal`、`wechatmp`、`wechatcom_app`、`dingtalk`、`feishu` 等
- `model`: 使用的AI模型名称
- `open_ai_api_key`: AI模型的API密钥
- `single_chat_prefix`: 私聊触发前缀
- `group_chat_prefix`: 群聊触发前缀
- `group_name_white_list`: 启用自动回复的群名称列表，填写 `["ALL_GROUP"]` 可对所有群生效
- `conversation_max_tokens`: 会话上下文最大字符数
- `character_desc`: 机器人的角色描述和系统提示词

### 3. 本地启动

在项目根目录执行：

```bash
python3 app.py
```

Windows 系统使用：

```bash
python app.py
```

启动成功后，如果使用 `web` 渠道，默认会在 `http://localhost:9899/chat` 启动Web服务，可在浏览器中访问进行对话测试。

### 4. 线上部署

#### 方式一：使用 nohup 后台运行

```bash
nohup python3 app.py > app.log 2>&1 &
```

查看运行日志：

```bash
tail -f app.log
```

查看进程：

```bash
ps -ef | grep app.py | grep -v grep
```

停止服务：

```bash
kill <进程ID>
```

#### 方式二：使用 systemd 服务（Linux）

创建服务文件 `/etc/systemd/system/ai-bot.service`：

```ini
[Unit]
Description=AI Chat Bot Service
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/path/to/your/project
ExecStart=/usr/bin/python3 /path/to/your/project/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable ai-bot
sudo systemctl start ai-bot
```

查看服务状态：

```bash
sudo systemctl status ai-bot
```

查看日志：

```bash
sudo journalctl -u ai-bot -f
```

#### 方式三：使用 Docker 部署

创建 `Dockerfile`：

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

构建镜像：

```bash
docker build -t ai-bot:latest .
```

运行容器：

```bash
docker run -d \
  --name ai-bot \
  -p 9899:9899 \
  -v $(pwd)/config.json:/app/config.json \
  ai-bot:latest
```

查看日志：

```bash
docker logs -f ai-bot
```

#### 方式四：使用 Docker Compose

创建 `docker-compose.yml`：

```yaml
version: '3.8'

services:
  ai-bot:
    build: .
    container_name: ai-bot
    ports:
      - "9899:9899"
    volumes:
      - ./config.json:/app/config.json
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
```

启动服务：

```bash
docker-compose up -d
```

查看日志：

```bash
docker-compose logs -f
```

## 模型配置

### OpenAI 模型

```json
{
  "model": "gpt-4o-mini",
  "open_ai_api_key": "YOUR_API_KEY",
  "open_ai_api_base": "https://api.openai.com/v1"
}
```

### Claude 模型

```json
{
  "model": "claude-sonnet-4-0",
  "claude_api_key": "YOUR_API_KEY"
}
```

### 通义千问

```json
{
  "model": "qwen-turbo",
  "dashscope_api_key": "YOUR_API_KEY"
}
```

### 百度文心

```json
{
  "model": "wenxin",
  "baidu_wenxin_api_key": "YOUR_API_KEY",
  "baidu_wenxin_secret_key": "YOUR_SECRET_KEY"
}
```

更多模型配置请参考 `config.py` 文件中的配置项说明。

## 接入渠道配置

### Web 网页

默认渠道，启动后访问 `http://localhost:9899/chat`：

```json
{
  "channel_type": "web",
  "web_port": 9899
}
```

### 终端

```json
{
  "channel_type": "terminal"
}
```

### 微信公众号

```json
{
  "channel_type": "wechatmp",
  "wechatmp_token": "TOKEN",
  "wechatmp_port": 80,
  "wechatmp_app_id": "APPID",
  "wechatmp_app_secret": "APPSECRET"
}
```

### 企业微信应用

```json
{
  "channel_type": "wechatcom_app",
  "wechatcom_corp_id": "CORPID",
  "wechatcomapp_token": "TOKEN",
  "wechatcomapp_port": 9898,
  "wechatcomapp_secret": "SECRET",
  "wechatcomapp_agent_id": "AGENTID",
  "wechatcomapp_aes_key": "AESKEY"
}
```

### 钉钉

```json
{
  "channel_type": "dingtalk",
  "dingtalk_client_id": "CLIENT_ID",
  "dingtalk_client_secret": "CLIENT_SECRET"
}
```

### 飞书

```json
{
  "channel_type": "feishu",
  "feishu_app_id": "APP_ID",
  "feishu_app_secret": "APP_SECRET",
  "feishu_token": "VERIFICATION_TOKEN",
  "feishu_port": 80
}
```

## 高级功能

### 语音识别

开启语音识别功能：

```json
{
  "speech_recognition": true,
  "group_speech_recognition": false,
  "voice_reply_voice": false
}
```

### 图片生成

配置图片生成触发词：

```json
{
  "image_create_prefix": ["画", "生成"],
  "text_to_image": "dall-e-3"
}
```

### 插件配置

在 `plugins/config.json` 中配置插件，支持角色切换、敏感词过滤、文档总结等功能。

## 常见问题

1. **端口被占用**：修改 `config.json` 中的端口配置
2. **API调用失败**：检查API密钥是否正确，网络连接是否正常
3. **依赖安装失败**：可尝试使用国内镜像源，或单独安装失败的包
4. **会话记忆不生效**：检查 `conversation_max_tokens` 配置是否合理

## 开发说明

项目采用模块化设计，主要目录结构：

- `bot/`: AI模型接口实现
- `channel/`: 接入渠道实现
- `plugins/`: 插件系统
- `common/`: 公共工具类
- `bridge/`: 消息桥接层

如需扩展新功能，可参考现有模块的实现方式。

## 许可证

MIT License
