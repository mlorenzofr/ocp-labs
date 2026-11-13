# libvirt

Configure KVM hypervisor libvirt storage pools and NAT virtual networks with DHCP and DNS served by libvirt's dnsmasq instance.

## Requirements

* RHEL 8 or RHEL 9

## Role Variables

* `libvirt_configure`. _Bool_. Run storage pool and virtual network configuration tasks. Defaults to `true`.
* `libvirt_dhcp_netmask`. _String_. IPv4 netmask for NAT networks when not set per network. Defaults to `'255.255.255.0'`.
* `libvirt_disable_system_dnsmasq`. _Bool_. Stop and disable the system `dnsmasq` service to avoid conflicting with libvirt networks. Defaults to `true`.
* `libvirt_metadata_plan`. _String_. `kvirt:plan` metadata value on defined networks. Defaults to `'libvirt'`.
* `libvirt_networks`. _List_. NAT networks to define. Defaults to `[]`.
* `libvirt_packages`. _List_. Extra packages to install with the libvirt stack. Defaults to `[]`.
* `libvirt_packages_dist`. _List_. OS packages for libvirt. Set from `vars/RedHat-8.yaml` or `vars/RedHat-9.yaml`.
* `libvirt_pool_name`. _String_. Name of the dir storage pool. Defaults to `'default'`.
* `libvirt_pool_path`. _String_. Filesystem path for the dir storage pool. Defaults to `'/var/lib/libvirt/images'`.

### Variables for `libvirt_networks` items

* `name`. _String_. Libvirt network name (15 characters maximum).
* `cidr`. _String_. Network CIDR used for bridge MAC calculation (`52:54:00:XX:YY:ZZ` from the network address).
* `gw`. _String_. Gateway address on the libvirt bridge.
* `dhcp_range`. _String_. DHCP range as `start,end`.
* `domain`. _String_. DNS domain for guest name resolution.
* `netmask`. _String_. IPv4 netmask. Defaults to `libvirt_dhcp_netmask`.

## Dependencies

None.

## Example Playbook

```yaml
---
- name: 'Configure libvirt'
  hosts:
    - 'hypervisor'
  gather_facts: true
  roles:
    - 'libvirt'
```

With host variables:

```yaml
libvirt_pool_path: '/home/libvirt'
libvirt_packages:
  - 'dnsmasq'
  - 'libvirt-daemon-driver-network'
  - 'edk2-ovmf'
libvirt_networks:
  - name: 'bmh-net'
    cidr: '192.168.122.0/24'
    gw: '192.168.122.1'
    dhcp_range: '192.168.122.10,192.168.122.250'
    domain: 'local.lab'
```

## License

BSD
