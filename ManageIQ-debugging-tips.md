# Debugging tips

### Load all Rails stuff, run code

```
be rails r you_script.rb
```

### Run queue from console

```
simulate_queue_worker
```

### Refresh a host
```
a = ExtManagementSystem.all[0]
EmsRefresh.refresh(a)
```

### Debug SmartState analysis
```
c.EmsCloud.first
c.vm_create_evm_snapshot(vm)
```

### Flush Memcache (sessions)
```
echo 'flush_all' | nc localhost 11211
```