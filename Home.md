Welcome to the dotfiles wiki!

```sh
sed -i.bak "s@http://archive.ubuntu.com/ubuntu/@mirror://mirrors.ubuntu.com/mirrors.txt@g" /etc/apt/sources.list && apt update && apt install -y curl && curl -sSL https://dotfiles.kaichan.info/new.sh | bash && mkdir -p /opt/ansible-venv && curl -sSL https://dotfiles.kaichan.info/venv/ubuntu-20.04-ansible-venv.tar.gz | tar zx --directory /opt/ansible-venv && apt install -y python3 && . /opt/ansible-venv/bin/activate && ansible --version
```