# Coding tips

### Rubocop autocorrect trivial stuff
```
rubocop -a -c .rubocop.yml app/helpers/application_helper/toolbar/*
```

### Run Brakeman

```
brakeman -f html -o /var/tmp/brakeman-$(date +%Y-%m-%d).html
```