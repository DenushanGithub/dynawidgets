# Beszel Container Monitor

A Dynacat widget that shows your Docker containers' **resource usage**, **uptime** and **health**, pulled directly from your Beszel instance.

![Beszel Containers Widget Preview](images/preview.png)

## Requirements

- A running Dynacat dashboard
- A running Beszel instance that your Dynacat host can reach
- A Beszel API key (created in step 1)

## Setup

### 1. Create a Beszel API key

1. Log in to Beszel and go to **Settings** > **API Keys**.
2. Under **Expires after**, choose how long the key stays valid. The default shown is 30 days.
3. Click **Create API key** and copy the key.

> [!CAUTION]
> The key has the same access as your account. Keep it private and never commit it to a repository.

### 2. Set the environment variables

Set both variables wherever Dynacat runs.

| Variable | Required | Description |
| --- | :---: | --- |
| `BESZEL_URL` | ✅ | URL of your Beszel instance, such as `http://192.168.1.XX:8090` |
| `BESZEL_API_TOKEN` | ✅ | The API key from step 1 |

Pick the example that matches your deployment:

<details>
<summary><b>Docker Compose</b></summary>

<br>

Add this under your Dynacat service:

```yaml
environment:
  - BESZEL_URL=http://192.168.1.XX:8090
  - BESZEL_API_TOKEN=your_api_key_here
```

</details>

<details>
<summary><b><code>.env</code> file (local installs)</b></summary>

<br>

```env
BESZEL_URL=http://192.168.1.XX:8090
BESZEL_API_TOKEN=your_api_key_here
```

</details>

<details>
<summary><b>Shell</b></summary>

<br>

```bash
export BESZEL_URL=http://192.168.1.XX:8090
export BESZEL_API_TOKEN=your_api_key_here
```

</details>

### 3. Add the widget

Add this to your dashboard configuration:

```yaml
- type: dynawidgets
  widget: beszel-container-monitor
  title: Docker Container Status
  update-interval: 60s
```

## Widget stopped working?

Your API key has probably expired or been revoked. Create a new one, update `BESZEL_API_TOKEN` and restart Dynacat.

> [!IMPORTANT]
> Changing your Beszel password, or selecting **Revoke all API keys**, invalidates **all** of your keys and signs you out of other devices.
