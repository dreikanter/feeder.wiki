Provisioning production server:

    bash ./provision_production.sh

Deployment:

    bash ./deploy_production.sh

Manually add ESCD key for a specific domain to the local known_hosts:

    ssh-keyscan -t ecdsa frf.im >> ~/.ssh/known_hosts

Remove ESCD key from local known_hosts:

    ssh-keygen -R frf.im

SSH connection to provisioned server (fresh Ubuntu 18 installation has "root" user):

    ssh -i ~/.ssh/feeder deploy@frf.im

Production log tail:

    ssh -i ~/.ssh/feeder deploy@frf.im "tail -f -n 100 /var/www/feeder/current/log/production.log"

Vacuum PostgresSQL DB:

    vacuumdb --analyze --dbname=feeder_production --username=postgres

Control systemd services:

    sudo systemctl daemon-reload

    sudo systemctl status delayed_job
    sudo systemctl status puma

    sudo systemctl start delayed_job
    sudo systemctl start puma
