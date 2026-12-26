# rwxroot.dev
Minimal, terminal-themed portfolio built with [Zola](https://www.getzola.org/)

## Build

```sh
zola build
```

## Serve
With [static-web-server](https://static-web-server.net/), config in this repo:

```sh
static-web-server --config-file /srv/rwxroot.dev/sws.toml
```

## Deploy
```sh
sudo mkdir -p /srv/rwxroot.dev/public
sudo chown -R rwxroot:rwxroot /srv/rwxroot.dev
zola build --output-dir /srv/rwxroot.dev/public --force
cp sws.toml /srv/rwxroot.dev/sws.toml
sudo cp sws.service /etc/systemd/system/sws.service
sudo systemctl daemon-reload
sudo systemctl enable --now sws.service
```
