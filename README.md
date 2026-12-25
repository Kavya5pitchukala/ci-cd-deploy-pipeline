# Auto Deploy API

A Python REST API in Docker. On every push to `main`, GitHub Actions runs the tests, deploys to a Linux server over SSH and checks `/health`.

## Run locally
```bash
python3 -m unittest -v
docker build -t api .
docker run -p 8000:8000 api
curl http://localhost:8000/health
```

## Server setup (AWS EC2, Ubuntu)
Check free-tier limits and set a billing alert first.
1. Launch the instance with a key pair. Allow SSH (port 22). GitHub runners use changing IPs, so this is usually open to all: keep key-only login and terminate the server when done.
2. On the server: `sudo apt update && sudo apt install -y docker.io curl`, then `sudo usermod -aG docker $USER` and log in again.
3. In the GitHub repo, under Settings > Secrets and variables > Actions, add:
   - `EC2_HOST`: public IP
   - `EC2_USER`: `ubuntu`
   - `EC2_SSH_KEY`: the private key text (never commit it)
   - `EC2_KNOWN_HOSTS`: output of `ssh-keyscan YOUR_IP` (verify the fingerprint)

## Limitations
No HTTPS, no rollback, and a short downtime during each deployment.
