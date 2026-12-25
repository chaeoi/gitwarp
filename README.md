# GitWarp

同时提供 Docker Registry 拉取代理和 GitHub 公共源码下载代理。下面以 `gitwarp.pages.dev` 为例。

## Docker 镜像拉取

Docker Hub 镜像直接前置当前域名：

```bash
docker pull gitwarp.pages.dev/alpine:latest
docker pull gitwarp.pages.dev/library/nginx:latest
docker pull gitwarp.pages.dev/bitnami/redis:latest
```

其他 Registry 保留原始 host：

```bash
docker pull gitwarp.pages.dev/ghcr.io/owner/image:tag
docker pull gitwarp.pages.dev/quay.io/prometheus/prometheus:latest
docker pull gitwarp.pages.dev/registry.k8s.io/pause:3.9
docker pull gitwarp.pages.dev/mcr.microsoft.com/dotnet/runtime:8.0
docker pull gitwarp.pages.dev/public.ecr.aws/nginx/nginx:latest
docker pull gitwarp.pages.dev/registry.gitlab.com/group/project/image:tag
docker pull gitwarp.pages.dev/gcr.io/distroless/static:latest
docker pull gitwarp.pages.dev/us-docker.pkg.dev/project/repo/image:tag
```

也可以配置为 Docker Hub mirror：

```json
{
  "registry-mirrors": ["https://gitwarp.pages.dev"]
}
```

仅支持拉取，不支持 push、delete、upload；带认证的请求不会被缓存。

## GitHub 下载加速

将原始下载域名和完整路径直接拼接在当前域名之后：

- **Raw 文件**（`raw.githubusercontent.com`）：
  ```bash
  curl -fLO https://gitwarp.pages.dev/raw.githubusercontent.com/owner/repo/main/path/to/file
  ```
- **源码压缩包**（`codeload.github.com`）：
  ```bash
  curl -fL https://gitwarp.pages.dev/codeload.github.com/owner/repo/zip/refs/heads/main -o repo.zip
  curl -fL https://gitwarp.pages.dev/codeload.github.com/owner/repo/tar.gz/refs/tags/v1.0.0 -o repo.tar.gz
  ```
- **公开 Release 附件**（`github.com`）：
  ```bash
  curl -fLO https://gitwarp.pages.dev/github.com/owner/repo/releases/download/v1.0.0/asset-name
  curl -fLO https://gitwarp.pages.dev/github.com/owner/repo/releases/latest/download/asset-name
  ```

仅放行上述三类公开下载路径，不接受任意目标域名或其他 GitHub 页面。分支、Tag 和 `latest` Release 附件默认缓存 5 分钟，固定 Tag 的 Release 附件缓存 24 小时，40 位 commit SHA 的不可变地址缓存 30 天。

## 自定义域名

绑定自定义域名后，页面示例与 Docker Registry 认证挑战中的 `realm`、`service` 会自动适配当前访问域名，直接使用自定义域名替换上述示例中的 `gitwarp.pages.dev` 即可。
