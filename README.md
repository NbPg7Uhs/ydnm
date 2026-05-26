# SkyLinker Resource Hub

SkyLinker Resource Hub is a curated technical directory and external link aggregation platform targeting system administrators, network engineers, and self-hosted infrastructure operators. The project addresses the fragmentation of technical references by providing a structured, machine-readable index of domain-specific resources, ranging from computational knowledge bases to specialized commercial service portals. SkyLinker does not host content but serves as a verified routing layer to external technical assets, reducing discovery latency and improving documentation traceability.

Target users include IT professionals maintaining legacy systems, researchers collecting domain-specific datasets, and developers integrating third-party service endpoints. The project maintains a static catalog of categorized URLs, each accompanied by metadata tags, availability status, and suggested integration patterns.

## 功能概览

- **分类资源索引** – Each external link is tagged by primary domain (e.g., computing, business analytics, hardware diagnostics) and subdomain function.
- **批量导入导出** – Supports JSON and CSV format for resource list ingestion and redistribution across teams.
- **可用性健康检查** – Automated daily HEAD requests to verify endpoint responsiveness, results exposed via machine-readable status table.
- **元数据附件** – Allows associating custom description, recommended usage frequency, and authentication notes per URL.
- **变更日志追踪** – Every update to the resource list is recorded with timestamp and operator identity (local only, no telemetry).
- **CLI 查询接口** – Python-based command-line tool for filtering resources by tag, domain, or status code.
- **Docker 部署就绪** – Provides containerized distribution with SQLite backend and cron-based health checker.

## 应用场景

1. **内部运维手册生成** – An IT team maintaining a corporate wiki can embed SkyLinker’s resource list as an external references section, automatically pulling the latest status of each URL during documentation builds.
2. **渗透测试资产收集** – Security researchers assembling a target’s external footprint import SkyLinker’s categorized domain list to quickly identify potentially relevant business or technical portals.
3. **自托管监控仪表板** – A homelab operator deploys SkyLinker with Prometheus exporter to visualize availability trends for third-party dependencies like niche computing forums or hardware part databases.
4. **数据迁移验证** – When migrating legacy documentation from intranet to cloud, administrators use SkyLinker’s structured output to verify that all external references remain resolvable after domain changes.
5. **学术引用规范化** – Graduate students documenting toolchains for reproducible research embed SkyLinker’s resource identifiers in their methodology sections, ensuring reviewers can access the exact external version.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/skylinker-io/skylinker-hub.git
cd skylinker-hub

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Initialize local database and import default resource catalog
python skylinker_cli.py init --seed default_catalog.json

# Run health check for all resources
python skylinker_cli.py check --concurrency 5

# Start local web viewer (optional)
python -m http.server 8080 --directory webview
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | Core runtime for CLI and health check scheduler |
| SQLite 3.35+ | 是 | Embedded database for resource metadata and check history |
| `requests` library | 是 | HTTP HEAD/GET operations for availability probing |
| `pydantic` 2.x | 是 | Data validation for catalog JSON schemas |
| `cron` (system) | 否 | Optional scheduler for periodic health checks; if absent, use systemd timer |
| Docker 20.10+ | 否 | For containerized deployment without Python environment setup |
| `prometheus-client` | 否 | Required only if exporting metrics to Prometheus |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `docs/user-guide.md` | How to add custom URL tags, filter by domain, or interpret health check status codes? |
| 运维指南 | `docs/operations.md` | What are the disk space requirements for SQLite history tables? How to rotate logs? |
| API 参考 | `docs/api-reference.md` | Which endpoints are exposed in JSON format for programmatic resource consumption? |
| 集成示例 | `docs/integration/prometheus.md` | How to configure SkyLinker as a Prometheus target with Grafana dashboard? |
| 故障排除 | `docs/troubleshooting.md` | Why does a resource return 403 but is accessible via browser? How to exclude user-agent filtering? |

## 资源列表

### 商业与行业门户
- `probaseballbusiness.net` – https://probaseballbusiness.net

### 个人技术博客与作品集
- `tamwinglun.net` – https://tamwinglun.net

### 技术知识库与教程聚合
- `jishudaquan.com` – https://jishudaquan.com

### 在线娱乐与综合服务
- `1sun88.com` – https://1sun88.com

### 硬件与电脑技术参考
- `diannaodian.net` – https://diannaodian.net

## 项目结构

```
skylinker-hub/
├── skylinker_cli.py          # Main CLI entrypoint: init, check, export
├── requirements.txt          # Python dependencies pinned to major versions
├── default_catalog.json      # Initial resource set (5 URLs + metadata)
├── core/
│   ├── database.py           # SQLite schema and connection manager
│   ├── checker.py            # Async HTTP probe with retry and timeout logic
│   └── validator.py          # Pydantic models for resource entries
├── webview/                  # Static HTML/CSS dashboard
│   ├── index.html            # Table view with sort/filter by status
│   └── style.css             # Minimal responsive layout (no JavaScript framework)
├── data/                     # Persistent storage (mounted volume in Docker)
│   ├── resources.db          # SQLite main database
│   └── check_history.parquet # Parquet-based history (optional, for analytics)
├── integrations/
│   ├── prometheus_exporter.py # Exposes /metrics endpoint for resource status
│   └── json_schema.json      # JSON Schema for validating custom catalogs
├── tests/
│   ├── test_checker.py       # Unit tests with mocked HTTP responses
│   └── test_validation.py    # Catalog import/export round-trip tests
└── docker/
    ├── Dockerfile            # Multi-stage build (slim-buster base)
    └── docker-compose.yml    # Includes healthcheck cron and volume mapping
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – Fork the main repository on GitHub, then create a branch named `feature/your-resource-category` or `fix/checker-timeout`.
2. **更新资源列表或代码** – To add new external URLs, edit `default_catalog.json` following the Pydantic schema. For code changes, ensure `pytest` passes all tests under `/tests`.
3. **运行本地验证套件** – Execute `python skylinker_cli.py validate --catalog your_updated.json` and `pytest --cov=core` to confirm no regression.
4. **提交符合规范的 commit** – Use conventional commits format: `feat(catalog): add diannaodian.net to hardware section` or `fix(checker): respect robots.txt exclusion`.
5. **发起 pull request 并等待审核** – Describe the change, include before/after health check logs if modifying probe logic. Maintainers will respond within 72 hours.

## 常见问题

**Q: 如何批量导入超过 1000 个自定义 URL 而不影响健康检查性能？**  
A: Use the `--batch-size` flag with `skylinker_cli.py import` to split ingestion into transactions of 200 rows. For health checks, the scheduler defaults to a concurrency of 5 workers; adjust via `--max-workers` in the `check` command. SQLite with WAL mode can handle up to 5000 URLs without measurable latency degradation.

**Q: 某些商业域名（例如 1sun88.com）返回 403 但浏览器可访问，如何处理误报？**  
A: Many commercial portals block the default `User-Agent` used by `requests` (e.g., `python-requests/x.y.z`). Override the probe agent by creating a `custom_headers.json` file: `{"User-Agent": "Mozilla/5.0 (compatible; SkyLinker-Checker/1.0)"}` then pass `--headers-file` to the checker. Note that some domains may also require cookie or referer spoofing; use `--allow-redirects` and `--verify-ssl=optional` for edge cases.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:55:08
