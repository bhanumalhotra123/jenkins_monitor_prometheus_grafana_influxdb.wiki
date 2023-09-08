Once you have an Ubuntu 18 server ready, you can find the latest version of the Prometheus binary to download at https://prometheus.io/download/

Or just copy/paste this pre created command below for prometheus-2.14.

wget https://github.com/prometheus/prometheus/releases/download/v2.18.1/prometheus-2.18.1.linux-amd64.tar.gz

If all is ok, then we can untar the gz archive.

tar xvfz prometheus-2.14.0.linux-amd64.tar.gz

Now CD into the folder

cd prometheus-2.14.0.linux-amd64

And start it

./prometheus --config.file=prometheus.yml

Prometheus should now be running.

You can visit it at http://[your ip address]:9090