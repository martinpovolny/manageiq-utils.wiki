# Debugging tips

### Load all Rails stuff, run code

```bash
be rails r you_script.rb
```

### Run queue from console

```ruby
simulate_queue_worker
```

### Refresh a host
```ruby
a = ExtManagementSystem.all[0]
EmsRefresh.refresh(a)
```

### Debug SmartState analysis
```ruby
c.EmsCloud.first
c.vm_create_evm_snapshot(vm)
```

### Flush Memcache (sessions)
```
echo 'flush_all' | nc localhost 11211
```

### Perf ###
```ruby
vm = Vm.where(:name => 'cu-24x7')[2]
vm.perf_capture('realtime', 3.days.ago.utc, Time.now.utc)
vm.perf_rollup_range(3.days.ago.utc, Time.now.utc, 'hourly')
```

The above should do. It should add the daily roll-ups to the queue.

```ruby
vm.perf_rollup_range(3.days.ago, Time.now, 'daily', TimeProfile.last)
vm.perf_rollup_range("2010-04-03T00:00:00Z", "2010-04-03T24:00:00Z", 'daily', TimeProfile.first.id)
```

### Notifications ###
```ruby
Notification.create(:subject => Host.last, :type => 'host_provisioned', :initiator => User.find_by(:userid => 'admin'))
```

### Create Generic Objects (GO) ###

https://gist.github.com/martinpovolny/4d960e550a7838a9b04cb4d8396514b0

### Create a OsProcess for working with "Running processes" ###

```ruby
os = VmOrTemplate.find_by(:name => 'amaya1').operating_system
OsProcess.new(:operating_system => os, :name => 'foobar.exe').save
```

### Update MiqRequests ###

So that you have fresh stuff to filter.

```
echo "update miq_requests set created_on = created_on + (select now() - max(created_on) from miq_requests), updated_on = updated_on + (select now() - max(created_on) from miq_requests), fulfilled_on = fulfilled_on + (select now() - max(created_on) from miq_requests)" | bundle exec rails dbconsole
```