Update your `~/.ssh/config` file with the following item:

```
Host *
  ControlMaster auto
  ControlPath ~/.ssh/sockets/%r@%h-%p
  ControlPersist 600
```

Make sure to manually create the sockets directory with the command `mkdir ~/.ssh/sockets`.

Details can be found [here](https://developer.rackspace.com/blog/speeding-up-ssh-session-creation/).