# Flask on AWS · K3s deployment pipeline

Follow a small Python API from a local test to a Kubernetes rollout. The project separates cloud provisioning, host configuration and application delivery so each stage can be reviewed independently.

[Project report](docs/rapport_devops.pdf) · [Presentation](docs/presentation_devops.pptx) · [Delivery workflow](.github/workflows/ci-cd.yml)

## Architecture

~~~mermaid
flowchart LR
  T[Terraform] --> E[AWS network and EC2 instances]
  E --> A[Ansible]
  A --> K[K3s cluster]
  F[Flask tests] --> D[Docker Hub]
  D --> K
~~~

| Stage | What to inspect |
| --- | --- |
| [Terraform](terraform/main.tf) | VPC, public subnet, routing, security group and cluster instances |
| [Ansible](ansible/playbook.yml) | Common host settings, Docker and K3s roles |
| [Kubernetes](k8s) | Namespace, configuration, deployment and service |
| [GitHub Actions](.github/workflows/ci-cd.yml) | Tests, image tags, rollout and deployment verification |

## Run the API locally

Use Python 3.11 in a virtual environment. This exercise requires no AWS account.

~~~sh
cd app
python -m pip install -r requirements.txt pytest
python -m pytest tests/test_app.py -v
python -m flask --app app run
~~~

Open [the API](http://127.0.0.1:5000/), then check [/healthOK](http://127.0.0.1:5000/healthOK), [/info](http://127.0.0.1:5000/info) and [/status](http://127.0.0.1:5000/status).

## Before deploying

Pushes to main and manual workflow runs can publish images and restart the Flask deployment. Review the inventory, network rules, workflow secrets and target cluster first. Provisioning AWS resources can incur charges.
