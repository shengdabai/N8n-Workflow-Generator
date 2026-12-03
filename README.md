# n8n 工作流生成器

这是一个用于草拟、查看和导出 n8n 工作流的 Web 应用。仓库包含 React 前端和 Express API，不包含 n8n 运行器。编辑页的试运行只做界面模拟，不会执行节点。

## 不用模型密钥的本机试用

从包含 [package.json](package.json) 的仓库根目录运行。需要 Node.js 22 或更新版本，使用项目锁定的 pnpm 10.14.0。

```sh
pnpm install --frozen-lockfile
pnpm run dev
```

用 Vite 在终端显示的本机地址打开页面，默认端口是 3000。后端默认监听 `127.0.0.1:3001`，开发前端将 `/api` 代理到 3001。没有模型密钥也能打开页面、检查健康状态和浏览 [模板页](src/pages/TemplatesPage.tsx) 的内置模板。先选模板，再进入编辑和导出页查看结构，不必点击 AI 生成。

```sh
curl --fail http://127.0.0.1:3001/api/health
curl --fail http://127.0.0.1:3001/api/templates
```

启动时端口冲突应先检查已有进程。改动后端端口时，要同步检查 [Vite 代理](vite.config.ts) 和浏览器使用的 API 地址。健康检查不验证供应商连通性。

## 页面与 API

| 入口 | 用途 |
| --- | --- |
| [首页](src/pages/HomePage.tsx) 与 [增强生成页](src/pages/EnhancedGenerator.tsx) | 自然语言生成入口。真实生成需要相应的服务端模型配置。 |
| [编辑页](src/pages/EditorPage.tsx) | 检查、调整当前工作流，保存在浏览器的模板不会自动同步至服务端。 |
| [模板页](src/pages/TemplatesPage.tsx) 和 [内置模板](data/templates/) | 查看或使用由 API 提供的模板。 |
| [导出页](src/pages/ExportPage.tsx) | 预览、复制或下载 JSON / YAML。 |
| [API 注册入口](api/server.ts) 与 [连接规范化](shared/workflowConnections.ts) | 实际路由、端口和连接数据转换。 |

| 方法和路径 | 用途 |
| --- | --- |
| `GET /api/health` | 本地状态和配置是否存在 |
| `GET /api/templates` | 模板列表 |
| `POST /api/workflows/generate` | 接收描述，可能请求模型 |
| `POST /api/export/export` | 将工作流转换为 JSON 或 YAML |

这些路径是应用接口。仓库没有在 `/api` 提供独立的 API 文档页面。

## 模型和运行边界

- 首页生成会把工作流描述交给服务端，配置模型后可能发送给供应商并产生费用。密钥只放服务端，不进入前端构建、示例或导出文件。不把用户数据或凭据作为试用输入。
- 导出将内部节点 ID 连接转换为 n8n 使用的节点名称。导出文件不包含凭据引用，但节点参数或正文仍可能含此前输入的内容。仓库没有锁定 n8n 版本，也不验证不同版本、第三方节点或凭据的兼容性。下载不代表工作流经过实际执行验证。
- API 默认只监听回环地址，没有面向公网的身份认证和请求配额。Dockerfile 的最终镜像只运行静态前端，不启动 Express，也不代理 API。构建可通过 `VITE_API_BASE_URL` 指定浏览器可访问的 API 地址。仓库里的部署配置不代表已有在线服务。

## 本机检查

```sh
pnpm check
pnpm lint
pnpm test
pnpm build
```

[CI](.github/workflows/ci.yml) 使用 Node.js 22 执行这些命令。[测试](tests/) 包括合成数据的源配置、连接规范化、工作流验证、请求边界及无密钥启动。静态构建和本机测试不证明能导入或运行于真实 n8n，也不验证供应商、真实账户或容器部署。

贡献请在独立分支提出 Pull Request，并说明实际验证范围。

## 许可证

MIT，见 [LICENSE](LICENSE)。

## 致谢

- [n8n](https://n8n.io/)
- [React Flow](https://reactflow.dev/)
- [OpenAI](https://openai.com/)
- [Tailwind CSS](https://tailwindcss.com/)
