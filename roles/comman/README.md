# Comman Role

Handles baseline system setup across Ubuntu/Debian nodes:
- Updates APT cache and upgrades packages
- Installs essential packages (`common_packages`)
- Creates application user and group
- Generates SSH keypair for the application user