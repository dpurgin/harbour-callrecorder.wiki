This page contains obsolete information and kept for history

***

####Automatic startup refuses to activate

See [#8](../issues/8)

This issue appears on fresh installs of 0.3-5.

**Solution**

Update to later version.

**Workaround**

Being the root user issue the following command:

```
# chown --recursive nemo:nemo /home/nemo/.config/systemd
```

####Empty list placeholder appears sometimes when having small number of recordings

See [#6](../issues/6)

**Workaround**

Restart the UI application