# fnndsc.epel

An Ansible Role to install the [EPEL repository](https://fedoraproject.org/wiki/EPEL).

This is a fork of [geerlingguy.repo-epel](https://github.com/geerlingguy/ansible-role-repo-epel),
with the following differences:

- On AlmaLinux, the officially provided `epel-release` is installed directly.
  - This feature was rejected upstream, see [geerlingguy/ansible-role-repo-epel#60](https://github.com/geerlingguy/ansible-role-repo-epel/pull/60#issuecomment-7851940689)
- No-op for unsupported distros.

## Example Playbook

```yaml
- hosts: servers
  roles:
    - fnndsc.epel
```

## License

MIT / BSD
