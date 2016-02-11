# Debugging tips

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