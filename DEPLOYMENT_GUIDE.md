# Erin Deployment Guide

## ✅ Current Status

Erin is **DEPLOYED and RUNNING** on your local machine!

- **Access URL**: https://localhost
- **Container Name**: erin
- **Status**: Running
- **Port**: 443

## 🔐 Login Credentials

- **Username**: (leave empty or any value)
- **Password**: `secure-password`

## 🚀 Quick Commands

### Access Erin
Open your browser and go to: **https://localhost**

(You'll see a certificate warning - this is normal for self-signed certificates. Click "Advanced" and proceed)

### View Logs
```bash
docker logs erin -f
```

### Stop Erin
```bash
cd /Users/abensalah/projects/erin
docker-compose down
```

### Start Erin
```bash
cd /Users/abensalah/projects/erin
docker-compose up -d
```

### Restart Erin
```bash
cd /Users/abensalah/projects/erin
docker-compose restart
```

### Check Status
```bash
docker ps | grep erin
```

## 📹 Adding Videos

1. Place your video files in the videos directory:
```bash
cp /path/to/your/video.mp4 /Users/abensalah/projects/erin/videos/
```

2. Supported formats: `.mp4`, `.webm`, `.ogg`

3. Refresh your browser to see new videos

### Video Naming Convention

Erin converts filenames to titles:
- `-` becomes a space
- `__` becomes ` - `

Examples:
- `Vegas-trip__Clip-1.mp4` → "Vegas trip - Clip 1"
- `Cooking__Recipe-Tutorial.mp4` → "Cooking - Recipe Tutorial"

## 🔄 Ansible Deployment

### Deploy/Re-deploy
```bash
cd /Users/abensalah/projects/erin/ansible
ansible-playbook playbook.yml
```

### Deploy with Custom Configuration
```bash
cd /Users/abensalah/projects/erin/ansible
ansible-playbook playbook.yml -e '{
  "erin_config": {
    "PUBLIC_URL": "https://localhost",
    "AUTOPLAY_ENABLED": true,
    "PROGRESS_BAR_POSITION": "top"
  }
}'
```

## 🔧 Configuration Options

Edit `/Users/abensalah/projects/erin/.env` or modify `ansible/playbook.yml`:

- `PUBLIC_URL`: Access URL (default: "https://localhost")
- `AUTH_ENABLED`: Enable authentication (default: true)
- `AUTH_SECRET`: Password hash
- `APP_TITLE`: Browser tab title
- `PROGRESS_BAR_POSITION`: "top" or "bottom"
- `AUTOPLAY_ENABLED`: Auto-play videos (default: false)
- `IGNORE_HIDDEN_PATHS`: Ignore hidden files (default: true)
- `SCROLL_DIRECTION`: "vertical" or "horizontal"
- `USE_CUSTOM_SKIN`: Custom CSS (default: false)

## 🔑 Change Password

1. Generate a new password hash:
```bash
docker run caddy caddy hash-password --plaintext "your-new-password"
```

2. Update the hash in `.env` file (double the `$` signs):
```bash
AUTH_SECRET=$$2a$$14$$your-new-hash-here
```

3. Restart Erin:
```bash
docker-compose restart
```

## 📁 Project Structure

```
/Users/abensalah/projects/erin/
├── ansible/                    # Ansible deployment files
│   ├── playbook.yml           # Main playbook
│   ├── inventory/hosts.yml    # Host inventory
│   ├── templates/             # Jinja2 templates
│   └── README.md             # Ansible documentation
├── videos/                    # Your video files go here
├── docker-compose.yml         # Docker Compose configuration
├── .env                       # Environment variables
└── DEPLOYMENT_GUIDE.md       # This file
```

## 🐛 Troubleshooting

### Port 443 already in use
```bash
# Find what's using port 443
sudo lsof -i :443

# Stop Erin and use a different port
docker-compose down
# Edit docker-compose.yml to use "8443:443"
docker-compose up -d
# Access at https://localhost:8443
```

### Container won't start
```bash
# Check logs
docker logs erin

# Remove and recreate
docker-compose down
docker-compose up -d
```

### No videos showing
```bash
# Check if videos directory exists and has files
ls -la /Users/abensalah/projects/erin/videos/

# Check container can see videos
docker exec erin ls -la /srv/videos
```

### Re-deploy from scratch
```bash
# Stop and remove everything
docker-compose down
docker rm erin

# Deploy with Ansible
cd ansible
ansible-playbook playbook.yml
```

## 📚 Additional Resources

- [Erin GitHub Repository](https://github.com/will-moss/erin)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Ansible Documentation](https://docs.ansible.com/)

---

**Need help?** Check the logs first: `docker logs erin -f`
