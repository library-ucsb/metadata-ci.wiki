# Jenkins shell scripts
## For PRs
The rest of the Jenkins project configuration is largely the same as https://github.com/ucsblibrary/alexandria/blob/master/doc/ci.md
```shell
# one of our Jenkins workers is broken so we have to hold its hand
# through every little thing
export PATH="~/.rbenv/bin:$PATH"
eval "$(rbenv init -)"

rm -rf metadata-ci
git clone --depth=1 https://github.com/ucsblibrary/metadata-ci.git

revision=$(git rev-parse HEAD | tr -d '\n')
changes=$(git --no-pager diff-tree -r --name-only --diff-filter=AM origin/master $revision)

pushd metadata-ci
bundle install
full_paths=$(for file in $changes; do echo "../$file"; done)

bundle exec bin/check $full_paths
```
## For testing master
```shell
# one of our Jenkins workers is broken so we have to hold its hand
# through every little thing
export PATH="~/.rbenv/bin:$PATH"
eval "$(rbenv init -)"

rm -rf metadata-ci
git clone --depth=1 https://github.com/ucsblibrary/metadata-ci.git

pushd metadata-ci
bundle install

bundle exec bin/check ../ingest-ready
```

## Downstream ingest job
```shell
# one of our Jenkins workers is broken so we have to hold its hand
# through every little thing
export PATH="~/.rbenv/bin:$PATH"
eval "$(rbenv init -)"

if ! rbenv versions | grep "$RBENV_VERSION" >/dev/null 2>&1; then
  rbenv install $RBENV_VERSION
fi

gem install --no-document bundler rake

rm -rf alexandria
if [[ "$ADRL" == "master" ]]; then
  git clone --depth=1 https://github.com/ucsblibrary/alexandria.git
else
  git clone https://github.com/ucsblibrary/alexandria.git
fi

revision=$(git rev-parse HEAD | tr -d '\n')
changes=$(git --no-pager diff-tree -r --name-only --diff-filter=AM origin/master $revision)

pushd alexandria

if [[ "$ADRL" == "stable" ]]; then
  # check out the latest tagged release
  git checkout -f "$(git tag -l | sort -n | tail -1)"
fi

bundle install
cp config/secrets.yml.template config/secrets.yml

bin/wrap
sleep 5

full_paths=$(for file in $changes; do echo "../$file"; done)

for file in $full_paths; do
  if [[ "$file" =~ .*\.csv$ ]]; then
    bin/ingest -f csv -m "$file"
  elif [[ "$file" =~ .*\.xml$ ]]; then
    bin/ingest -f mods -m "$(dirname file)/../collection"
    bin/ingest -f mods -m "$file"
  else
    echo "Don't know how to ingest $file" >&2
    exit 1
  fi
done

bin/unwrap

trap { bin/unwrap } INT TERM
```