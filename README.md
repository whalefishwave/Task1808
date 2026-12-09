# 加密源码包

本仓库提供一个可直接运行的加密源码包与启动说明，不描述具体业务场景。

## 源码包

- 根目录压缩包与 [Release v1.0](https://github.com/whalefishwave/Task1808/releases/tag/v1.0) 附件为同一份文件。
- SHA-256：`814b0b61d10502a3d5164aad814e6a5b1b52a22623a104517377de0744daa92a`
- 共 58 个文件，AES-256 加密。**解压密码不随包、不随仓库发布**，仅通过单独渠道提供给有权限的接收方。

## 启动说明

解压后进入包内目录：

```bash
7z x Task1808_submittal.7z
cd Task1808
pip install -r requirements.txt
python -m uvicorn app.api:app --host 127.0.0.1 --port 8000
```

一行命令用 Docker Compose 启动（首选）：

```bash
TASK1808_HTTP_PORT=18081 bash start_docker.sh
```

启动后访问 `/health` 应返回 200；端口被占用时改 `TASK1808_HTTP_PORT`。包内说明文档含完整接口与验证记录。
