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

### Perf ###
```
vm = Vm.where(:name => 'cu-24x7')[2]
vm.perf_capture('realtime', 3.days.ago.utc, Time.now.utc)
vm.perf_rollup_range(3.days.ago.utc, Time.now.utc, 'hourly')
```

The above should do. It should add the daily roll-ups to the queue.

```
vm.perf_rollup_range(3.days.ago, Time.now, 'daily', TimeProfile.last)
vm.perf_rollup_range("2010-04-03T00:00:00Z", "2010-04-03T24:00:00Z", 'daily', TimeProfile.first.id)
```

### Notifications ###
```
Notification.create(:subject => Host.last, :type => 'host_provisioned', :initiator => User.find_by(:userid => 'admin'))
```