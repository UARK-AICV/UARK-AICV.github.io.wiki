# SSH Configuration
### 1. generate private and public keys
```
ssh-keygen
```

`id_rsa` is the private key and `id_rsa.pub` is the public key.

### 2. ssh config
Open `~/.ssh/config` and add the Host lists like the following. All servers in the lab can be accessed via `turing` outside the campus network. Change the `[uark_name]`, `[server_name]`, and `[user_name]` accordingly. 

```
Host turing
  HostName turing.csce.uark.edu
  User [uark_name]
  IdentityFile ~/.ssh/id_rsa

Host [server_name]
  HostName [server_name].ddns.uark.edu
  User [user_name]
  IdentityFile ~/.ssh/id_rsa
  ProxyCommand ssh turing -W %h:%p
```

### 3. copy the public key to the remote server
* Linux shell
```
ssh-copy-id usr_name@host
```

* Windows Powershell
```
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh host "cat >> .ssh/authorized_keys"
```

