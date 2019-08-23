Schedule blocked IPs update:

```
0 */2 * * * cd /var/www/feeder/current && RAILS_ENV=production /home/deploy/.rbenv/shims/bundle exec rails r scripts/update_blocked_ips.rb > /var/www/feeder/current/log/cron-blocked-ips.log 2>&1
```
