# Zylogra — AI-Assisted Log Analysis & Observability

**Zylogra** is a log analysis, root-cause detection, and observability platform for engineering and SRE teams.

🌐 **Website:** [https://www.zylogra.com](https://www.zylogra.com) · 🎥 **Watch Demo:** [https://youtu.be/a4PG3JPq5Og](https://youtu.be/a4PG3JPq5Og) · 📚 **Docs:** [https://www.zylogra.com/docs](https://www.zylogra.com/docs)

---

### Getting Started (CLI)
```bash
# 1. Install the CLI
pip install git+https://github.com/Zylogra/zylogra-cli.git

# 2. Configure your workspace & API token
export ZYLOGRA_API_URL="https://www.zylogra.com"
export ZYLOGRA_API_TOKEN="your-api-token"

# 3. Upload a log file for analysis
zylogra upload path/to/error.log
```

---

### Core Capabilities
- **Root-Cause Analysis:** Multi-provider AI analysis paired with rule-based parsing for `.log`, `.txt`, `.json`, `.csv`, and `.gz` files.
- **Durable FIFO Queue:** Background queue processing for uploaded log files and incident tracking.
- **Kubernetes Diagnostics:** Read-only cluster, pod, and workload log inspection.
- **Model Context Protocol (MCP):** SSE-based MCP endpoint (`/api/mcp/v1/sse`) for Cursor, Claude Desktop, and VS Code.
- **Privacy Controls:** Pattern-based sensitive data redaction, audit logs, and role-based access control.

---

### Open-Source Developer Ecosystem
Our core SaaS platform is proprietary and hosted at [www.zylogra.com](https://www.zylogra.com). Below are our open-source developer tools and integration templates:

| Repository | Description |
| :--- | :--- |
| [`zylogra-cli`](https://github.com/Zylogra/zylogra-cli) | Python CLI to upload log files to Zylogra |
| [`zylogra-mcp-examples`](https://github.com/Zylogra/zylogra-mcp-examples) | MCP client configurations (`/api/mcp/v1/sse`) for Cursor, Claude, and VS Code |
| [`zylogra-k8s-integrations`](https://github.com/Zylogra/zylogra-k8s-integrations) | Kubernetes RBAC, Docker uploader, and log-forwarding templates |

---

### Security & Support
- **Vulnerability Disclosure:** Report security issues responsibly to [zylogra.official@gmail.com](mailto:zylogra.official@gmail.com).
- **Support & Inquiries:** [https://www.zylogra.com/contact](https://www.zylogra.com/contact)
