# ansible-digitalocean-vpn
Ansible role for creating a personal VPN via DigitalOcean.
Configures a DigitalOcean droplet (or any Ubuntu server) as an
OpenVPN server and sets up a local client connection.

### Usage
```
ansible-galaxy install -r requirements.yml --force
ansible-playbook examples/digitalocean-vpn.yml
```

The example playbook expects an inventory with a host named `vpn`
that points to an Ubuntu server reachable over SSH. It configures
that host as an OpenVPN server and, where supported, configures
a client connection on the localhost.

If you have NetworkManager installed (particularly `nmcli`), then the VPN connection
will be automatically activated. If you don't have NetworkManager, use the
OpenVPN config file at `openvpn_files/client.ovpn` to import into whatever
you use to manage network settings.

After running the playbook, check that you are really using VPN:

```
curl ipecho.net/plain
```

That command should return two different IP addresses with and without the VPN
connection activated.

## Requirements

* ansible
* DigitalOcean account

You should have Ansible installed. See [below for installation details](#installing-ansible).

### Installing Ansible
If you haven't used Ansible before, you'll need to install it before provisioning your VPN server.
On most platforms, the simplest way is to use pip:

```
pip install --upgrade ansible
```

On Debian/Ubuntu, consider using the PPA, so updates are installed
automatically as part of the system-wide package management:

```
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible
```

If you run into trouble, see the [official Ansible docs](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-pip) for installation help.
On OS X Mavericks, you may need to [provide an additional flag](https://stackoverflow.com/questions/22390655/ansible-installation-clang-error-unknown-argument-mno-fused-madd)
to the pip install command.

### Setting up a DigitalOcean account
If you don't have a DigitalOcean account, you can sign up for one
via [this affiliate link](https://www.digitalocean.com/?refcode=2b67db67a01d)
 and we'll both get $10 credit. (The website is digitalocean.com/signup if you don't want to use an affiliate link.)
Once you sign up, make sure to add an SSH key to your account so you can connect to your droplets.

## Contributing
Pull requests are welcome. Thanks to Timur Batyrshin for the [original version](https://github.com/timurb/ansible-digitalocean-vpn).

### Resources
These resources were invaluable while writing the script.

  * [@timurb's original version](https://github.com/timurb/ansible-digitalocean-vpn)
  * [DigitalOcean OpenVPN guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-ubuntu-14-04)
  * [NetworkManager dbus docs](https://developer.gnome.org/NetworkManager/unstable/spec.html#org.freedesktop.NetworkManager.Settings.Connection)

## License and Author

* Authors:: Timur Batyrshin, Conor Schaefer
* License:: Apache 2.0
