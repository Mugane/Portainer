
# Portainer Templates for AI & DevOps

## The templates

This repository contains custom Portainer templates (Docker stacks). Once you run Portainer, they will provide a GUI-based configuration & install for the following Docker-based apps/services:

<details>
<summary>AI</summary>
<table><tbody>
<!--
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/dify.png" width="50" height="50"></td>
  <td><strong>Dify</strong></td>
  <td>Open-source platform for building LLM applications, agents, and RAG workflows.</td>
 </tr>
-->
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/langflow.png" width="50" height="50"></td>
  <td><strong>Langflow</strong></td>
  <td>Visual low-code platform for building, running, and deploying AI agents and workflows.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/localai.png" width="50" height="50"></td>
  <td><strong>LocalAI</strong></td>
  <td>Open-source AI engine with integrated web UI and OpenAI-compatible API. Supports LLMs, vision, audio, image and video generation.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/omniroute.png" width="50" height="50"></td>
  <td><strong>OmniRoute</strong></td>
  <td>Self-hosted AI gateway with a unified OpenAI-compatible endpoint, MCP/A2A support, fallback, and Redis-backed caching. Includes the Redis sidecar.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/orca.png" width="50" height="50"></td>
  <td><strong>Orca Web UI</strong></td>
  <td>Headless Orca server (AI agent orchestrator) with its web UI.</td>
 </tr>
</tbody></table>
</details>
<details>
<summary>DevOps</summary>
<table><tbody>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/forgejo.png" width="50" height="50"></td>
  <td><strong>Forgejo</strong></td>
  <td>Self-hosted Git service for hosting repositories, code review, issue tracking, and collaboration. A fully open-source git platform without hidden paywalled features.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/git-http-server.png" width="50" height="50"></td>
  <td><strong>Git HTTP Server</strong></td>
  <td>A lightweight (Alpine) server that answers git clone requests over http/s to a specified repository folder. It serves repository contents to Git clients. It does nothing else. You get no web UI, accounts, issues, or pull requests (unless you configure HTTP authentication manually).</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/nginx-php-alpine.png" width="50" height="50"></td>
  <td><strong>NGINX &amp; PHP (Alpine)</strong></td>
  <td>PHP-FPM 8.3 &amp; Nginx 1.24 on Alpine Linux (trafex/php-nginx).</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/nginx-hello-world.png" width="50" height="50"></td>
  <td><strong>NGINX Hello World</strong></td>
  <td>NGINX webserver that serves a simple page containing its hostname, IP address and port as well as the request URI and the local time of the webserver.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/php-apache-debian.png" width="50" height="50"></td>
  <td><strong>PHP/Apache (Debian)</strong></td>
  <td>The official PHP/Apache image on Debian Linux (php:latest) with selectable version and other options.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/registry.png" width="50" height="50"></td>
  <td><strong>Registry</strong></td>
  <td>Docker image registry.</td>
 </tr>
 <tr>
  <td><img src="https://upload.wikimedia.org/wikipedia/commons/0/08/Blank_1x1.png?alt=https://mugane.github.io/Portainer/assets/icons/traefik-reverse-proxy.png" width="50" height="50"></td>
  <td><strong>Traefik Reverse Proxy</strong></td>
  <td>Serve apps (including locally hosted apps) via custom domains through automatic IP routing. Can be configured to work over VPN only (Wireguard) or over the open internet (via Cloudflare Tunnels).</td>
 </tr>
</tbody></table>
</details>

## Setup
### Installing Portainer
Prerequisites: You will need docker installed and either curl/wget or git.

1. Run directly
    To run portianer directly without cloning this repository, navigate to the folder where you want to base your container mounts and run:
    ```
    # Download the Docker Compose file:
    curl -o docker-compose.yml https://raw.githubusercontent.com/Mugane/Portainer/main/docker-compose.yml
    docker compose up -d # Run Portianer via Docker Compose
    ```

2. Clone & Run
    You don't need to clone the repository to run Portainer or load the templates, but you do need to do this if you want to add your own or contribute to the project:
    ```
    git clone https://github.com/Mugane/Portainer.git # Clone the repository
    cd Portainer
    docker compose up -d # Run Portianer via Docker Compose
    ```
### Loading the templates
After installing Portainer, load the templates into the default list by changing the App Templates URL (under [Settings](http://localhost:9000/#!/settings)) to [https://mugane.github.io/Portainer/templates.json](https://mugane.github.io/Portainer/templates.json)

Be sure to check out these [Tampermonkey](https://github.com/Mugane/Tampermonkey) scripts that include a [Portainer dropdown selector](https://github.com/Mugane/Tampermonkey/blob/main/screenshots/portainer-template-url-history.png) that uses local storage memory to remember previously saved template URLS so you can switch easily.

## Contributing (Modifying the templates)

See [DEVELOPMENT.md](DEVELOPMENT.md) for local testing setup tips and conventions.

See [CONTRIBUTING.md](CONTRIBUTING.md) for instructions on how to submit contributions (and thank you!).
