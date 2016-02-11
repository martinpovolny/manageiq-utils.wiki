# Coding tips

### Rubocop autocorrect trivial stuff
```
rubocop -a -c .rubocop.yml app/helpers/application_helper/toolbar/*
```

### Run Brakeman

```
brakeman -f html -o /var/tmp/brakeman-$(date +%Y-%m-%d).html
```

### Ctags for Ruby to be consumed by VIM

```
ripper-tags -R --exclude=vendor -f .tags
```