# Beszel Container Monitor

This widget provides an overview of your Docker containers' resource usage, uptime, and health indicators, pulled directly from your Beszel instance.

## Preview

![Beszel Containers Widget Preview](images/preview.png)

## Setup

> [!NOTE]
> You will need a running Beszel instance that your Dynacat host can reach.

### 1. Get Your Beszel API Key

1. Log in to your Beszel instance and go to **Settings** > **API Keys**.
2. Under **Expires after**, choose how long the key should remain valid (the default shown is 30 days).
3. Click **Create API key** and copy it for the next step.

> [!CAUTION]
> The key has the same access as your account. Keep it private and never commit it to a repository.

> [!IMPORTANT]
> The widget will stop working when the key expires or is revoked. Selecting **Revoke all API keys** invalidates all of your keys and signs you out of other devices. Changing your password has the same effect.

### 2. Configure Environment Variables

Set the following variables where Dynacat runs.

| Variable | Required | Description |
| --- | :---: | --- |
| `BESZEL_URL` | ✅ | URL of your Beszel instance (e.g., `http://192.168.1.XX:8090`) |
| `BESZEL_API_TOKEN` | ✅ | The API key you created in step 1 |

Choose the example that matches your deployment:

<details>
<summary><b>.env file (local installs)</b></summary>

```env
BESZEL_URL=http://192.168.1.XX:8090
BESZEL_API_TOKEN=your_api_key_here
```

</details>

<details>
<summary><b>Docker Compose</b></summary>

```yaml
environment:
  - BESZEL_URL=http://192.168.1.XX:8090
  - BESZEL_API_TOKEN=your_api_key_here
```

</details>

<details>
<summary><b>Shell</b></summary>

```bash
export BESZEL_URL=http://192.168.1.XX:8090
export BESZEL_API_TOKEN=your_api_key_here
```

</details>

### 3. Add the Widget

Add the following to your dashboard configuration:

```yaml
- type: dynawidgets
  widget: beszel-container-monitor
  title: Docker Container Status
  update-interval: 60s
```
