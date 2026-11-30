WE'll have two projects:

a
b

```shell
git tag -a v1.1.0-b -m "Test message"
GITHUB_TOKEN=$(gh auth token) PROJECT=b git cliff --latest --tag-pattern 'v.*-b$'
git tag -d v1.1.0-b
```

```shell
git tag -a v1.1.0-a -m "Test message"
GITHUB_TOKEN=$(gh auth token) PROJECT=a git cliff --latest --tag-pattern 'v.*-a$'
git tag -d v1.1.0-a
```


```shell
git tag -a v1.1.0 -m "Test message"
GITHUB_TOKEN=$(gh auth token) git cliff --latest --tag-pattern 'v.*$'
git tag -d v1.1.0
```

