Apache Mesos (the 'M' in SMACK) will be the resource manager for our project.  The initial setup instructions [can be found here](https://dcos.io/docs/1.9/installing/cloud/gce/#-a-name-install-a-install-the-dc-os-gce-scripts), but note that they are not up to date.  Here are a few minor changes we'll have to make:

* Be sure to set the region to `us-east1-b`
* Update `/etc/ansible/ansible.cfg` instead of `~/.ansible.cfg`

The crux of the configuration is in the `hosts` and `group_vars/all` files of the [dcos-gce repo](https://github.com/dcos-labs/dcos-gce).  They should look something like this.  Note that you should use the `internal ip` rather than the `public ip`.

`hosts`:

    [masters]
    master0 ip=10.142.0.6 ansible_ssh_pass="" ansible_ssh_user="conor_murphy"
    
    [agents]
    agent[0000:9999]
    
    [bootstrap]
    bootstrap

`group_vars/all`

    project: dsci6008b
    subnet: default
    login_name: conor_murphy
    bootstrap_public_ip: 10.142.0.5
    zone: us-east1-b
    master_boot_disk_size: 10
    master_machine_type: n1-standard-8
    master_boot_disk_type: pd-standard
    agent_boot_disk_size: 10
    agent_machine_type: n1-standard-8
    agent_boot_disk_type: pd-standard
    agent_instance_type: "MIGRATE"
    agent_type: private
    start_id: 0001
    end_id: 0001
    gcloudbin: /usr/bin/gcloud
    image: 'centos-7-v20161027'
    image_project: 'centos-cloud'
    bootstrap_public_port: 8080
    cluster_name: cluster_name
    scopes: "default=https://www.googleapis.com/auth/cloud-platform"
    dcos_installer_filename: dcos_generate_config.sh
    dcos_installer_download_path: "https://downloads.dcos.io/dcos/stable/commit/0ce03387884523f02624d3fb56c7fbe2e06e181b/{{ 
    dcos_installer_filename }}"
    home_directory: "/home/{{ login_name }}"
    downloads_from_bootstrap: 2
    dcos_bootstrap_container: dcosinstaller

### Starting the Master and Agent Nodes

In the bootstrap node in the `dcos-gce` directory you can start the master node with `ansible-playbook -i hosts install.yml`.  You can start the agents using `ansible-playbook -i hosts add_agents.yml --extra-vars "start_id=0001 end_id=0006 agent_type=private"`.  You can change the `end_id` to spin up more resources.

### Running DCOS Locally and Executing on Google Cloud

In the bootstrap node, run `dcos auth login` and work through the directions.  [See the directions here.](https://dcos.io/docs/1.9/cli/install/)  Once you're setup to run dcos commands locally that execute on the cloud, run the following:

    dcos package install cassandra
    dcos package install spark
    dcos package install kafka

There can be some challenges with using the command line tools so you can also install packages using the GUI (under universe -> packages).

### Where I got stuck

I tried to follow [Mesosphere's fork of killrweather](https://github.com/mesosphere/killrweather) to deploy the app.  Similar to Mesosphere's work, I created a file named `marathon-tables.json` that I ran using `dcos marathon app add ./marathon-tables.json`.  This file looks as follows:

    {
        "id": "/cartesianproduct2/tables",
        "container": {
            "type": "DOCKER",
            "docker": {
                "image": "spotify/cassandra",
                "network": "HOST"
            }
        },
        "cmd": "wget https://gist.githubusercontent.com/conorbmurphy/bf4d6b2b10eb7ea1652b33518379bb41/raw/4c9e2bba9422883c1a550a9997ce2445b41e03b2/cassandra_tables.cql && /usr/bin/cqlsh -e \"source 'cassandra_tables.cql';\" <????> <???> && sleep 99999999",
        "cpus": 0.1,
        "mem": 256.0
    }

The challenge lies in the question marks above.  I would get a connection error in the error logs of this service.  I reached out to Mesosphere about this issue and have not yet received a response
