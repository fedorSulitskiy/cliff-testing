WE'll have two projects:

a
b

git tag -a v1.1.0-b -m "Test message"
GITHUB_TOKEN=$(gh auth token) PROJECT=b git cliff --latest --tag-pattern 'v.*-b$'
git tag -d v1.1.0-b

git tag -a v1.1.0-a -m "Test message"
GITHUB_TOKEN=$(gh auth token) PROJECT=b git cliff --latest --tag-pattern 'v.*-a$'
git tag -d v1.1.0-a


## [1.1.0-a] - 2026-11-30

Test message

### 🚀 Features

- ([b24aeb3](https://github.com/fedorSulitskiy/cliff-testing/commit/b24aeb31382ff6577b044d74f000c69ab654731e)) Added cliff.toml - by @fedorSulitskiy
- ([74de11f](https://github.com/fedorSulitskiy/cliff-testing/commit/74de11fab199a97fcd8efa3aa3689d9f0039c5d9)) *(b)* Somefunc for b - by @fedorSulitskiy

