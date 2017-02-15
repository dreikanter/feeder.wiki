Prod log tail:

    ssh -i ~/.ssh/scaleway deploy@frf.im "tail -f -n 100 /var/www/feeder/current/log/production.log"
