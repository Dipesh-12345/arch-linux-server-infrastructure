# SSH configuration

OpenSSH was used for remote administration. The documented settings disabled direct root login and restricted access to named accounts.

See `../configuration/ssh/sshd_config.example` for a sanitised example.

```bash
sudo sshd -t
sudo systemctl status sshd
```

Validate configuration before reloading the service. Never commit private keys or passwords.
