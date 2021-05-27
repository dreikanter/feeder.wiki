Preventing `pg` gem installation error on macOS:


```bash
brew install libpq
gem install pg -- --with-pg-config=/usr/local/opt/libpq/bin/pg_config
```