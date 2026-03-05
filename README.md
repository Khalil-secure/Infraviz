# Infra Viz

**YAML → Interactive Architecture Diagrams**

Paste or drop your Ansible inventory and get an interactive graph with dependencies, services, and install requirements visualised in real time.

![InfraViz demo](Infra_Viz_demo.gif)

## Features

- Drop an entire Ansible folder — reads `inventory/`, `group_vars/`, `host_vars/` automatically
- Focus mode — hover any node to dim unrelated hosts
- `depends_on` arrows with edge labels
- Persistent detail panel with bidirectional dependency graph
- Right-click to add/remove dependencies live on the graph
- Search by hostname, group, or IP
- Session auto-saved to localStorage — reopen tab, everything is where you left it
- **Share button** — generates a URL with the YAML encoded in the hash, shareable with anyone
- **Export/Import session** — download a `.json` snapshot, restore it on any machine
- PNG export

## Deploy to Vercel

```bash
npm i -g vercel
vercel --prod
```

Or connect your GitHub repo in the Vercel dashboard — it will detect the `vercel.json` and deploy automatically.

## Local use

Just open `index.html` in a browser. No build step, no dependencies beyond the bundled js-yaml CDN script.

## YAML format

```yaml
all:
  children:
    webservers:
      hosts:
        web01:
          ansible_host: 10.0.1.10
          services: [nginx, php-fpm]
          install: [nginx, php8.1-fpm]
          depends_on: [db01]
    databases:
      hosts:
        db01:
          ansible_host: 10.0.2.10
          services: [postgresql]
          install: [postgresql-15]
```

Supports standard Ansible inventory format including multi-file projects.
