## No Snap
https://www.baeldung.com/linux/snap-remove-disable

## Docker
https://docs.docker.com/engine/install/ubuntu/

## Firefox apt
https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions
As I see the `Pin-Priority` should be `1001` instead of `1000`.

## Syncthing
https://apt.syncthing.net/
https://docs.syncthing.net/users/faq.html#inotify-limits

## Tailscale
https://tailscale.com/download

## Synology
sudo dpkg -i bin/synology-drive-client-15724.x86_64.deb

## Homebrew
https://brew.sh/

## Pyenv
https://github.com/pyenv/pyenv?tab=readme-ov-file#installation

## Signal
https://www.signal.org/fr/download/#

## QGIS
https://qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu

## Disable animations
gsettings set org.gnome.desktop.interface enable-animations false

## Azure
https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt

## Other
```bash
sudo apt-get update
sudo apt-get install tailscale python-is-python3 python3-venv python3-pip npm curl syncthing thinkfan firefox vim oathtool \
libncurses-dev pipenv openjdk-17-jdk openjdk-21-jdk gnome-tweaks chrome-gnome-shell gir1.2-gtop-2.0 gir1.2-nm-1.0 gir1.2-clutter-1.0 gnome-system-monitor \
lm-sensors fancontrol signal-desktop openfortivpn qgis qgis-plugin-grass vlc \
flatpak gnome-software-plugin-flatpak libpq-dev postgresql-client-common xsel azure-cli pwgen postgresql-client network-manager-fortisslvpn-gnome

python3 -m venv .venv

pip install argcomplete thefuck requests pyyaml flake8 pep8-naming bashcolor pre-commit
pip install -e ~/workspace/scan-to-paperless

gopass clone git@github.com:camptocamp/geospatial-projects-pass.git gs/projects --sync gitcli
gopass clone git@github.com:camptocamp/geospatial-ci-pass.git gs/ci --sync gitcli
gopass mounts add private /home/sbrunner/Backup/password-store-private

install-backup --dry-run
install-backup

sudo adduser ${USER} docker
sudo usermod -aG docker $USER
```

## Flatpack
https://flatpak.org/setup/Ubuntu
```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

## GpgFrontend
https://www.gpgfrontend.bktus.com/overview/downloads/
```bash
flatpak install flathub com.bktus.gpgfrontend
```
