### Key Commands and Points

| Step         | Command/Action                                     | Description                                            |
|--------------|-----------------------------------------------------|--------------------------------------------------------|
| Check Keys   | `cd ~/.dummy_ssh && ls`                             | List files in `.dummy_ssh` directory.                  |
| Validate Key | `ssh-keygen -E md5 -lf ~/.dummy_ssh/dummy_key.pub`  | Print fingerprint and compare with Dummy Portal.       |
| Generate Key | `ssh-keygen -t ed25519 -f ~/.dummy_ssh/dummy_key`   | Create new ED25519 SSH key named `dummy_key`.          |
| Add Key      | Copy `~/.dummy_ssh/dummy_key.pub` contents          | Paste into Dummy User Portal.                          |
| SSH Config   | Create `config` file and add Host configuration     | Optional, for specifying key usage for Dummy service.  |
| Connect      | `ssh dummy_env@dummy_env.dummy_service.net`         | Connect to Dummy service environment using SSH.        |
