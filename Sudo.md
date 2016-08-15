#Sudo

You can [install](https://cydia.saurik.com/package/sudo/) sudo to root privileges.

In iFile, or other file browser, go to /etc/sudoers, edit it and add:

```
   mobile ALL=(ALL) NOPASSWD: ALL
```

Now, you can run a command as root:

```bash
   sudo [command]
````
