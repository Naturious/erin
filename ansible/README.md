# Erin Ansible Deployment

This Ansible setup automates the deployment of the Erin video feed application using Docker Compose.

## Prerequisites

- Ansible installed on your system
- Docker and Docker Compose available on target hosts
- For macOS: Docker Desktop running

## Quick Start

### Local Testing

1. Navigate to the ansible directory:
```bash
cd ansible
```

2. Run the playbook for local deployment:
```bash
ansible-playbook playbook.yml
```

3. Access Erin at https://localhost (accept the self-signed certificate warning)

### Production Deployment

1. Update `inventory/hosts.yml` with your production server details
2. Run the playbook targeting production:
```bash
ansible-playbook playbook.yml -e target_hosts=production
```

## Configuration

### Environment Variables

You can override default configuration by passing extra variables:

```bash
ansible-playbook playbook.yml -e '{
  "erin_config": {
    "PUBLIC_URL": "https://your-domain.com",
    "AUTH_ENABLED": true,
    "AUTOPLAY_ENABLED": true,
    "PROGRESS_BAR_POSITION": "top"
  }
}'
```

### Available Configuration Options

- `PUBLIC_URL`: The public URL for accessing Erin (default: "https://localhost")
- `AUTH_ENABLED`: Enable/disable authentication (default: true)
- `AUTH_SECRET`: Hashed password for authentication
- `APP_TITLE`: Browser tab title
- `PROGRESS_BAR_POSITION`: "top" or "bottom"
- `AUTOPLAY_ENABLED`: Enable autoplay (default: false)
- `IGNORE_HIDDEN_PATHS`: Ignore hidden files/directories (default: true)
- `SCROLL_DIRECTION`: "vertical" or "horizontal"
- `USE_CUSTOM_SKIN`: Enable custom CSS (default: false)

## Directory Structure

```
ansible/
├── ansible.cfg          # Ansible configuration
├── inventory/
│   └── hosts.yml       # Host inventory
├── templates/
│   ├── env.j2          # Environment file template
│   └── docker-compose.yml.j2  # Docker Compose template
├── playbook.yml        # Main deployment playbook
└── README.md          # This file
```

## Default Credentials

- **Username**: (leave empty or any value)
- **Password**: `secure-password`

To change the password, generate a new hash:

```bash
docker run caddy caddy hash-password --plaintext "your-new-password"
```

Then update the `AUTH_SECRET` in the playbook or pass it as an extra variable.

## Managing the Deployment

### View logs
```bash
cd /Users/abensalah/projects/erin
docker-compose logs -f
```

### Stop the service
```bash
cd /Users/abensalah/projects/erin
docker-compose down
```

### Restart the service
```bash
cd /Users/abensalah/projects/erin
docker-compose restart
```

### Re-deploy with Ansible
```bash
cd ansible
ansible-playbook playbook.yml
```

## Adding Videos

Place your video files (`.mp4`, `.webm`, `.ogg`) in the `videos/` directory:

```bash
cp /path/to/your/video.mp4 /Users/abensalah/projects/erin/videos/
```

Refresh your browser to see the new videos.

## Troubleshooting

- **Docker not running**: Make sure Docker Desktop is running on macOS
- **Port 443 already in use**: Stop other services using port 443 or change the port mapping
- **Certificate warning**: This is normal for self-signed certificates. Click "Advanced" and proceed
- **No videos showing**: Make sure you have video files in the `videos/` directory
- **Check container logs**: `docker logs erin`
