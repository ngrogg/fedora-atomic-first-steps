# Fedora Atomic First Steps

## Overview
Some helpful steps to setting up a basic Fedora Atomic install.
Kinoite was used, it likely doesn't make that much of a difference.

## First boot, update + configure flathub
Enable RPM Fusion repos: <br>
`sudo rpm-ostree install \` <br>
`https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \` <br>
`https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm` <br>

Enable additional Fedora workstation repos: <br>
`sudo rpm-ostree install fedora-workstation-repositories`

Update system packages + any installed flatpaks: <br>
`rpm-ostree upgrade; flatpak update --assumeyes`

Enable flathub for user: <br>
`flatpak remote-add --if-not-exists --user flathub https://flathub.org/repo/flathub.flatpakrepo`

Reboot to finish update and load in expanded flatpak repo.

## Second boot, install packages
Install flatpaks as desired: <br>
`flatpak install --user --assumeyes com.heroicgameslauncher.hgl` <br>
`flatpak install --user --assumeyes com.valvesoftware.Steam` <br>
`flatpak install --user --assumeyes org.blender.Blender` <br>
`flatpak install --user --assumeyes org.godotengine.Godot` <br>
`flatpak install --user --assumeyes org.kde.kdenlive` <br>
`flatpak install --user --assumeyes org.kde.krdc` <br>
`flatpak install --user --assumeyes org.kde.krita` <br>
`flatpak install --assumeyes org.videolan.vlc` <br>

This was just a few packages to give an idea. Note the use of the Application ID.

Use the Application ID to remove any possible ambiguity.

For example there are several GoDot flatpaks: <br>
`$ flatpak search godot` <br>
`Godot Engine (C… Easily create 2D and 3D games org.godotengine.GodotSharp   4.3 stable flathub` <br>
`Godot 3 (C#/.NE… Easily create 2D and 3D games oorg.godotengine.Godot3Sharp 3.6 stable flathub` <br>
`Godot 3          Easily create 2D and 3D games oorg.godotengine.Godot3      3.6 stable flathub` <br>
`Godot Engine     Easily create 2D and 3D games oorg.godotengine.Godot       4.7 stable flathub` <br>
`godl             Godot version manager         oio.github.sockeye_d.godl    1.3 stable flathub` <br>

Just trying to install "godot" will prompt the user to select a version: <br>
`$ flatpak install godot` <br>
`Looking for matches…` <br>
`Similar refs found for ‘godot’ in remote ‘flathub’ (user):` <br>
`1) app/org.godotengine.godot.BaseApp/x86_64/3.6-25.08` <br>
`2) app/org.godotengine.godot.BaseApp/x86_64/3.3-23.08` <br>
`3) app/org.godotengine.GodotSharp/x86_64/stable` <br>
`4) app/org.godotengine.godot.BaseApp/x86_64/3.1.1` <br>
`5) app/org.godotengine.Godot3/x86_64/stable` <br>
`6) app/org.godotengine.godot.BaseApp/x86_64/4.3-24.08` <br>
`7) app/org.godotengine.godot.BaseApp/x86_64/3.5-23.08` <br>

Not a desirable outcome in any kind of hands-off automated scripts. Something the `--assumeyes` flag will allow.

Next, make sure any available packages are from the rpmfusion repos and that rpm-ostree tracks it: <br>
`sudo rpm-ostree update --uninstall $(rpm -q rpmfusion-free-release) \` <br>
`    --uninstall $(rpm -q rpmfusion-nonfree-release) \` <br>
`    --install rpmfusion-free-release \` <br>
`    --install rpmfusion-nonfree-release` <br>

Skipping that step can cause any rpmfusion packages to fail to upgrade when rebasing to new releases or desktops.

At this point if any layered software is needed here is when it should be installed: <br>
`rpm-ostree install \` <br>
`    distrobox \` <br>
`    vim-enhanced \` <br>
`    zsh` <br>

These packages were chosen just to highlight the command, not as an endorsement of whether or not to layer packages.

Have that argument somewhere else!

If any layered packages were installed reboot to complete the install: <br>
`systemctl reboot`

## Third boot, post-install configs
If no layered packages were installed in the last boot just continue from here. Below is an example to configure a basic firewalld profile.

### Configure a basic firewalld profile

#### Enable firewall
`sudo systemctl enable --now firewalld` <br>

#### Set default zone to public, assume untrusted networks
`sudo firewall-cmd --set-default-zone=public` <br>

#### Disable forwarding
`sudo firewall-cmd --permanent --zone=public --remove-masquerade` <br>

#### Disable ssh firewall rules
`sudo firewall-cmd --permanent --zone=public --remove-service=ssh` <br>

#### Configure logging for "low" equivalent
`sudo firewall-cmd --set-log-denied=unicast` <br>

#### Reload firewall rules, list rules
`sudo firewall-cmd --reload` <br>
`sudo firewall-cmd --list-all` <br>

Make any other desired change, load configs, sign into things etc.

### Configure Toolbox/Distrobox containers

Create any toolbox containers if needed: <br>
`toolbox create dev_box`

Alternatively use distrobox: <br>
`distrobox create --name CONTAINER_NAME --image DISTRO:VERSION`

Ex. <br>
`distrobox create --name dev_environment --image fedora:latest`

Install packages or run commands on those containers if needed. <br>
Toolbox command: <br>
`toolbox run --container dev_box sudo dnf install ansible git vagrant -y`

Distrobox command: <br>
`distrobox enter --name CONTAINER_NAME -- COMMAND`

Ex. <br>
`distrobox enter dev_environment -- sudo dnf install falkon -y`

Export from Distrobox if needed: <br>
`distrobox-export --app falkon`

## Misc.
Update command: <br>
`rpm-ostree upgrade; flatpak update --assumeyes; flatpak uninstall --unused`

Pin current build: <br>
`sudo ostree admin pin 0`

Useful before rebasing or major upgrades.
