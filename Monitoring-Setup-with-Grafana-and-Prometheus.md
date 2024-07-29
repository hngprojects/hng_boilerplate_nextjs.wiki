# Comprehensive Monitoring Solution with Grafana and Prometheus

# Overview
This documentation provides an in-depth guide to setting up a robust monitoring system using Grafana and Prometheus. Effective monitoring and alerting are integral to DevOps practices, helping ensure that your systems and applications operate as expected. This guide will help you establish a monitoring infrastructure to boost your confidence in system reliability and performance.

# Objectives
* Install and Configure Prometheus and Grafana: 
  
  Set up Prometheus for metric collection and Grafana for data visualization.

* Create and Configure Grafana Dashboards: 
  
  Develop dashboards to visualize metrics.
 
* Set Up Alerts Based on Collected Metrics: 

  Configure alerting to notify you of potential issues.

* Ensure Proper Data Retention and Access Control: 
  
  Manage data storage and user access.

# Table of Contents

1. [Installing Prometheus and Grafana](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#installing-prometheus-and-grafana)
  * [Prometheus Installation](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#prometheus-installation)
  * [Grafana Installation](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#grafana-installation)

2. [Configuring the Monitoring Dashboards](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#configuring-the-monitoring-dashboards)
  * [Setting up a Server Metrics Dashboard](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#setting-up-a-server-metrics-dashboard)
  * [Setting up an Application Metrics Dashboard](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#setting-up-an-application-metrics-dashboard)

3. [Configuring Alerting](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#configuring-alerting)
  * [Configuring Alert Manager](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#configuring-alert-manager)
  * [Setting up Alerting on Grafana Dashboard](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#setting-up-alerting-on-grafana- 
    dashboard)
4. [Data Retention and Access Control](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#data-retention-and-access-control)
  * [Configuring Data Retention](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#configuring-data-retention)
  * [Configuring Access Control](https://github.com/hngprojects/hng_boilerplate_nextjs/wiki/_new#configuring-access-control)


## Installing Prometheus and Grafana
### Prometheus Installation
1. **Download Prometheus**: Obtain the latest version from the Prometheus website.
2. **Extract the Archive**:

```sh
tar xvfz prometheus-*.tar.gz
```

3. **Move to Installation Directory**:

```sh
sudo mv prometheus-* /usr/local/prometheus
```
4. **Create a Prometheus User**:
```sh
sudo useradd --no-create-home --shell /bin/false prometheus
```

5. **Set Up Directories and Permissions**:
```sh
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
sudo chown prometheus:prometheus /etc/prometheus
sudo chown prometheus:prometheus /var/lib/prometheus
```
6. **Copy Configuration Files**:
```sh
sudo cp prometheus.yml /etc/prometheus/
sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
```
7. **Create a Systemd Service File**:
```sh
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
ExecStart=/usr/local/prometheus/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus/

[Install]
WantedBy=multi-user.target

```
8. **Enable and Start Prometheus**:
```sh
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
```
## Grafana Installation
### Download and Install Grafana:
```sh
sudo apt-get install -y apt-transport-https software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```
**Create a Grafana User**:
```sh
sudo useradd --no-create-home --shell /bin/false grafana
```
**Set Up Directories and Permissions:**
```sh
sudo chown grafana:grafana /usr/local/grafana
```
**Create a Systemd Service File**:
```sh
#!/bin/bash

# Check if script is run as root
if [ "$EUID" -ne 0 ]
  then echo "Please run as root"
  exit
fi

# Function to create user and group
create_user_and_group() {
    local name=$1
    local home=$2
    
    # Create group if it doesn't exist
    if ! getent group $name > /dev/null 2>&1; then
        groupadd --system $name
    fi

    # Create user if it doesn't exist
    if ! getent passwd $name > /dev/null 2>&1; then
        useradd --system -g $name -d $home -s /sbin/nologin $name
    fi

    # Create home directory if it doesn't exist
    if [ ! -d "$home" ]; then
        mkdir -p $home
        chown $name:$name $home
    fi

    echo "User and group '$name' created with home directory '$home'"
}

# Create users and groups
create_user_and_group prometheus /var/lib/prometheus
create_user_and_group grafana /var/lib/grafana
create_user_and_group node_exporter /var/lib/node_exporter
create_user_and_group alertmanager /var/lib/alertmanager

echo "All users and groups have been created successfully."
```
