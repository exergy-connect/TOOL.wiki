# Basic T👀L: Web browser with SSH client to access server resources

A basic minimal setup consists of a web browser (tested with Chrome 90.0.4430.212).
For easy switching between web content and an SSH terminal we suggest [Chrome SSH plug-in](https://chrome.google.com/webstore/detail/secure-shell-app/pnhechapfaindjhompbnflcldabbghjo) and [Dualless](https://chrome.google.com/webstore/detail/dualless/bgdpkilkheacbboffppjgceiplijhfpd).

It is recommended to use a non-root account to connect to the server. For ease of access, you can generate a public/private key pair like this:
( note: When viewed on GitHub, you should see a copy button when hovering over the code below; paste the result into your SSH terminal )
```
([[ -f ~/.ssh/id_rsa ]] || ssh-keygen -h); cat ~/.ssh/id_rsa.pub
```
The resulting public key can be copied into the SSH client configuration (example given below is for Mosh)

# Mobile Shell (Mosh)
[Mosh](https://mosh.org/) is a modern SSH client optimized for intermittent mobile usage. It connects just like a regular SSH client, but then starts a local user program and switches to UDP for the remainder of the session. Connections can use standard SSH security mechanisms like [private-key authentication](https://github.com/rpwoodbu/mosh-chrome/wiki/Key-based-ssh-Authentication).

![Mosh ssh key setting](https://github.com/exergy-connect/TOOL/blob/main/images/Mosh_ssh_key.PNG)