# Network Automation Project

A network automation project I am building both for fun and to learn the ropes of network provisioning, automation, configuration management, cybersecurity, and more. 

## Documentation for 3rd-party software

This project currently uses [ContainerLab](https://containerlab.dev/), [Arista cEOS](https://arista.my.site.com/AristaCommunity/s/article/Getting-Started-with-cEOS-lab-in-Containerlab), [Docker](https://docs.docker.com/), [Ansible](https://docs.ansible.com/), and rsyslog's [ROSI Collector](https://docs.rsyslog.com/doc/deployments/rosi_collector/index.html).

## Setup

To use, first install [Docker](https://docs.docker.com/). Then download an Arista cEOS image (4.36.2F recommended, no others tested), and set it up as a Docker image. ContainerLab provides a guide [here.](https://containerlab.dev/manual/kinds/ceos/)

Then [install ContainerLab.](https://containerlab.dev/quickstart/#installation)

The ContainerLab topology file uses the `CEOS_IMAGE` environment variable to point to the docker image, and Asnible also uses environment variables for credentials. Set up a `.env` file using the provided `lab.env.example` file and import it with 
```bash
set -a && source lab/lab.env && set +a
```

To use the playbooks you will need to install `ansible-core` and the Ansible eos collection (`ansible-galaxy collection install arista.eos`).

Monitoring requires the ROSI container stack. Follow [this step](https://docs.rsyslog.com/doc/tutorials/deploy_rsyslog_rosi_stack.html#step-1-deploy-rosi-collector) to install the stack.

Once the stack is installed run the below command in the root project folder.

```bash
sudo -v && ansible-playbook lab/ansible/playbooks/setup.yaml
```

To tear down the lab run the below command.

```bash
sudo -v && ansible-playbook lab/ansible/playbooks/stop-lab.yaml
```

The lab can be started and used without the ROSI Collector with the below command.

```bash
sudo -v && ansible-playbook lab/ansible/playbooks/start-lab.yaml
```

This starts the lab with no rsyslog forwarding configurations. To add them in later use this command.
 
```bash
ansible-playbook lab/ansible/playbooks/configure-ceos-monitoring.yaml
```

## Use

You can get command line access to any of the nodes listed by ContainerLab (`clab inspect -t [topofile]`) by using the following command:

```bash
docker exec -it clab-NetAutoLab-<node-name> Cli
```

To view the Grafana dashboard, open `http://127.0.0.1:3000`
To generate logs quickly, run the `loop7-ceos.yaml` and/or `rm-loop7-ceos.yaml` playbooks. If the dashboard shows `no data` make sure that you've either started the lab using the `setup.yaml` playbook, or the `start-lab.yaml` AND `configure-ceos-monitoring.yaml` playbooks above.

## Repository layout

```text
.
├── ansible.cfg
├── lab/
│   ├── ansible/
│   │   ├── inventories/
│   │   └── playbooks/
│   ├── lab.env
│   └── topology.clab.yaml
├── rosi-collector/
│   └── rsyslog/ # Cloned upstream rsyslog repo (ROSI Collector source)
└── README.md
```
## Future additions

I currently plan on expanding this project as my playground for networking, automation, cybersecurity, and more as I grow. I've already started to work on adding event-driven automation since I have added the ROSI container, which has implemented a Grafana dashboard into the environment.
