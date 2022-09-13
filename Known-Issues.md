# Known Issues
A document that contains all known issues with Assam-Solid Cloud.

## 1. Issue: Github Clone fail issue
When `git clone`ing some repository from Github, there might be a bug with cloning.

```
fatal: unable to access 'https://github.com/google/benchmark/': Could not resolve host: github.com
```

### Solution
Add nameserver `8.8.8.8` and `8.8.4.4` to `/etc/resolv.conf`
```
sudo echo "nameserver 8.8.8.8" >> /etc/resolv.conf
sudo echo "nameserver 8.8.4.4" >> /etc/resolv.conf
```