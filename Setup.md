# Basic T👀L: Web browser with SSH client to access server resources



```
([[ -f ~/.ssh/id_rsa ]] || ssh-keygen -h); cat ~/.ssh/id_rsa.pub
```

# Mobile Shell (Mosh)
[Mosh](https://mosh.org/) is a modern SSH client optimized for intermittent mobile usage. It connects just like a regular SSH client, but then starts a local user program and switches to UDP for the remainder of the session. Connections can use standard SSH security mechanisms like [private-key authentication](https://github.com/rpwoodbu/mosh-chrome/wiki/Key-based-ssh-Authentication).

![Mosh ssh key setting](https://github.com/exergy-connect/TOOL/blob/main/images/Mosh_ssh_key_setting.png)