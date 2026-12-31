## Pre-run notes

1. Clone the repository and navigate to the directory
1. Inspect `hosts.yml` and the `vars.yml` files to ensure they match your current setup
1. Run `./install.sh` to install Ansible and its requirements
1. Create `secret.yml` files under the `group_vars` and `host_vars` subdirectories:
   1. In `group_vars/all/secret.yml` add the following:

      ```
      github_token: GITHUB_PERSONAL_ACCESS_TOKEN_FOR_ADDING_SSH_KEY_HERE
      ```

   1. In `host_vars/JacksonBox/secret.yml` add the following:

      ```
      dynamic_dns_password: DYNAMIC-DNS-SERVICE-PASSWORD-HERE
      plex_claim: Plex claim code (https://account.plex.tv/claim)
      hardcover_api_token: Hardcover API token (https://hardcover.app/account/api)
      pi_hole_web_password: Pi-hole web admin password
      ```

1. Get a Wireguard configuration file from your VPN provider and place it at `roles/web/files/wg0.conf`.

1. Run `ansible-vault encrypt **/secret.yml roles/web/files/wg0.conf` and provide a password to encrypt the files. Note that all `secret.yml` files are ignored by `.gitignore`.

## Running

Use `ansible-playbook -K --ask-vault-pass playbook.yml` to run the playbook. Use the `--limit "<hostname>"` option to run the playbook on specific hosts, e.g. `ansible-playbook -K --ask-vault-pass --limit "JacksonBox,RaspberryPi" ./playbook.yml`, or `--limit <group name>` to run on a single group, e.g. `ansible-playbook -K --ask-vault-pass --limit "servers"`.

## Post-run notes

### EvanDesktop

- Open MEGAsync, sign in and choose which folders to sync.

### JacksonBox

- Log in to MEGA so that backups can be uploaded: run `cd ~/backups && docker compose run --build --rm backups mega-cmd`, enter `login <email>` and follow the prompts, then enter `quit`.
- When first configuring Plex, do the following:
  1.  Run `ssh -L 32400:localhost:32400 <web server SSH alias>` to open a tunnel from the server to your machine
  1.  Go to http://localhost:32400/web in a browser and sign in to Plex, and complete the given steps.
  1.  Go to Settings -> <media server name> -> Settings -> Remote Access and click "Enable Remote Access"
- When first configuring qBitorrent, find the default credentials by running `docker logs qbittorrent` on the web server.
- The default credentials for a new Calibre Web installation are username `admin` and password `admin123`.
