---
layout: default
title: "Build your first Kubernetes cluster on AWS with Terraform"
description: "A beginner's guide: create an Amazon EKS cluster with Terraform, deploy a small voting app, understand the network, then delete everything."
---

# Build your first Kubernetes cluster on AWS with Terraform
{:.no_toc}

A step-by-step guide for people who are new to Terraform and AWS.
{:.lead}

<details class="toc" markdown="1">
<summary>Contents</summary>

* TOC
{:toc}

</details>

## Introduction

In this guide you create a Kubernetes cluster on AWS, put a small voting website on it, open the site in your browser, and delete everything at the end.

Every step has the same shape: **what we do**, **the command**, and **what you should see**. You do not need to install anything on your computer.

| **You need** | **Details** |
|---|---|
| **An AWS account** | Your own account, or a training playground. I used the KodeKloud AWS playground |
| **Permissions** | An administrator user. The lab creates IAM roles, EC2 machines and an EKS cluster |
| **A default VPC** | Every AWS account has one in each region, unless somebody deleted it |
| **Time** | About one hour. Creating the cluster takes around 10 minutes of it |

> **This lab costs money in your own AWS account.** Expect roughly 0.25 US dollars per hour for the cluster, the three machines and their public IP addresses, plus a little for the disks. Check the current [EKS](https://aws.amazon.com/eks/pricing/) and [EC2](https://aws.amazon.com/ec2/pricing/on-demand/) prices, and do not skip [the last part](#part-6-delete-everything).

All account numbers, public IP addresses and resource names in the outputs below are examples. Yours will be different.

The screenshots come from my own lab. I masked the account number, the public addresses and the AWS identifiers. The red boxes show what to look at.

## Part 1: The basics

### What we build

<a class="shot" href="images/eks-architecture.svg"><img src="images/eks-architecture.svg" alt="Architecture: admin and visitor, EKS control plane, default VPC, Internet gateway, security group, three nodes in three zones, EBS disk" style="width:100%" loading="lazy"></a>

### The words to know

| **Word** | **In simple words** | **If you know VMware / NSX** |
|---|---|---|
| **Region** | A place in the world where AWS has datacenters, such as `us-east-1` | A group of sites |
| **Zone** | One or more separate datacenters inside a region, such as `us-east-1a` | A site |
| **VPC** | Your private network in AWS | All your segments behind one Tier-1 |
| **Subnet** | A part of the VPC, in one single zone | A segment |
| **Internet gateway** | The door between the VPC and the Internet | The Tier-0 |
| **Security group** | The firewall rules of a machine | The Distributed Firewall |
| **EC2** | The AWS service that runs virtual machines | Your VMs |
| **EKS** | Kubernetes where AWS runs the control plane for you | A vCenter that somebody else manages |
| **Node** | An EC2 machine that runs your applications | An ESXi host |
| **Pod** | The smallest thing Kubernetes runs: one or more containers | A very small VM |
| **IAM role** | A set of permissions given to a machine or a service | A vCenter role |

The last column is only a comparison to help you start. The products do not work in exactly the same way.

### Terraform in one minute

With Terraform, you do not click in the console. You describe what you want in text files, and Terraform creates it.

| **Command** | **What it does** | **Does it change AWS?** |
|---|---|---|
| `terraform init` | Downloads the plugins it needs | No |
| `terraform plan` | Shows what would change | No |
| `terraform apply` | Shows the plan, then makes the changes | Yes, after you type `yes` |
| `terraform destroy` | Deletes what it created | Yes, after you type `yes` |

Terraform writes down everything it created in a file called the **state** (`terraform.tfstate`). Two rules:

- **Do not delete it** before the end. Without it, Terraform no longer knows what to delete.
- **Never put it in Git.** It contains secrets. In this lab, it holds a private SSH key.

## Part 2: Prepare your terminal

We use **CloudShell**, a terminal inside the AWS console that is already connected to your account. `git`, `kubectl` and the AWS command line are already there.

### Step 2.1: Open CloudShell

1. Sign in to the AWS console.
2. At the top right, choose the region **United States (N. Virginia)**, which is `us-east-1`.
3. Click the CloudShell icon **`>_`** in the top bar.

Check who you are:

```bash
aws sts get-caller-identity
```

You should see your account number and your user:

```text
{
    "UserId": "AIDAEXAMPLEID",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/lab-user"
}
```

### Step 2.2: Install Terraform

This downloads Terraform, checks that the file is the one HashiCorp published, and puts it in your `bin` folder.

```bash
mkdir -p ~/bin /tmp/tf && cd /tmp/tf
curl -sO https://releases.hashicorp.com/terraform/1.5.7/terraform_1.5.7_linux_amd64.zip
curl -s https://releases.hashicorp.com/terraform/1.5.7/terraform_1.5.7_SHA256SUMS | grep linux_amd64 | sha256sum -c
unzip -o -q terraform_1.5.7_linux_amd64.zip terraform && mv terraform ~/bin/
export PATH=~/bin:$PATH
terraform version
```

You should see `OK` after the file name, then `Terraform v1.5.7`. Terraform may add that a newer version exists. You can ignore this: 1.5.7 is the version I used for this cluster.

### Step 2.3: Two useful settings

```bash
export AWS_PAGER=''
export TF_DATA_DIR=/tmp/tf-eks
```

- `AWS_PAGER=''` makes the `aws` commands print everything at once.
- `TF_DATA_DIR` puts the large Terraform plugins in `/tmp`, because the CloudShell home folder is limited to 1 GB.

> **If CloudShell closes**, open it again and run these three lines before you continue. Your code and your state are still in your home folder.
>
> ```bash
> export PATH=~/bin:$PATH AWS_PAGER='' TF_DATA_DIR=/tmp/tf-eks
> cd ~/eks-lab/eks
> terraform init
> ```

## Part 3: Create the cluster

### Step 3.1: Get the code

The Terraform code comes from the public [KodeKloud EKS course repository](https://github.com/kodekloudhub/amazon-elastic-kubernetes-service-course). The `git checkout` line selects one exact version, so that you work with the same code as this guide.

```bash
git clone https://github.com/kodekloudhub/amazon-elastic-kubernetes-service-course.git ~/eks-lab
cd ~/eks-lab
git checkout -q e379afe34e754835b2bbd463e1b2407a25888a24
cd eks
ls
```

The files that matter:

| **File** | **What it creates** |
|---|---|
| `eks.tf` | The EKS cluster, named `demo-eks` |
| `nodes.tf` | The three machines, their firewall and their permissions |
| `data.tf` | Nothing. It looks up your default VPC and its subnets |
| `policies.tf` | The permission to manage disks and load balancers |
| `variables.tf` | The settings: names, Kubernetes version, number of machines |

### Step 3.2: Add what is missing

The original code does not cover everything our app needs. We make four changes.

| **Change** | **Why** |
|---|---|
| Authentication mode `API_AND_CONFIG_MAP` | Needed for the next line to work |
| Access entry for the nodes | Without it, the machines run but never join the cluster |
| EBS CSI add-on | Lets Kubernetes create a disk for the database |
| Port 30080 open | Lets you open the website from the Internet |

First, change the authentication mode in `eks.tf`:

```bash
sed -i 's/"CONFIG_MAP"/"API_AND_CONFIG_MAP"/' eks.tf
grep authentication_mode eks.tf
```

You should see `"API_AND_CONFIG_MAP"`.

Then create one new file for the other three changes. Copy and paste the whole block:

```bash
cat > lab-extras.tf <<'EOF'
# 1. Allow the machines to join the cluster
resource "aws_eks_access_entry" "nodes" {
  cluster_name  = aws_eks_cluster.demo_eks.name
  principal_arn = aws_iam_role.node_instance_role.arn
  type          = "EC2_LINUX"
}

# 2. Allow Kubernetes to create disks
resource "aws_eks_addon" "ebs_csi" {
  cluster_name = aws_eks_cluster.demo_eks.name
  addon_name   = "aws-ebs-csi-driver"

  configuration_values = jsonencode({
    defaultStorageClass = { enabled = true }
  })

  depends_on = [aws_autoscaling_group.nodes, aws_eks_access_entry.nodes]
}

# 3. Open the port of the website
resource "aws_vpc_security_group_ingress_rule" "vote_nodeport" {
  description       = "Vote app NodePort (lab)"
  security_group_id = aws_security_group.node_security_group.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 30080
  to_port           = 30080
}
EOF
```

> **`0.0.0.0/0` means the whole Internet**, and the site uses HTTP without encryption. This is acceptable for a short lab with no real data. Do not do this in production.

### Step 3.3: Look at the plan

```bash
terraform init
terraform plan
```

You should see a last line close to this one:

```text
Plan: 29 to add, 0 to change, 0 to destroy.
```

Make a habit of reading this line every time. Here, nothing is changed and nothing is destroyed, so it is safe to continue.

<a class="shot" href="images/01-plan-list.jpg"><img src="images/01-plan-list.jpg" alt="Terraform plan listing the resources that will be created" style="width:85%" loading="lazy"></a>

*Terraform lists every object it is going to create.*

### Step 3.4: Create it

```bash
terraform apply
```

Read the `Plan:` line again, then type `yes`. The cluster takes around 10 minutes, and many lines saying `Still creating...` are normal.

<a class="shot" href="images/02-plan-yes.jpg"><img src="images/02-plan-yes.jpg" alt="Terraform apply: plan line and yes" style="width:75%" loading="lazy"></a>

*Check the plan line, then type yes. My screenshot says 26 because I took it before adding the three resources of step 3.2.*

<a class="shot" href="images/03-still-creating.jpg"><img src="images/03-still-creating.jpg" alt="Terraform shows Still creating" style="width:62%" loading="lazy"></a>

*While the cluster is being created, Terraform prints a line every 10 seconds.*

You can follow the creation in the AWS console: search for **EKS**, then open **Clusters**.

<a class="shot" href="images/04-eks-creating.jpg"><img src="images/04-eks-creating.jpg" alt="EKS console: cluster demo-eks, status Creating" style="width:78%" loading="lazy"></a>

*The cluster exists, with the status Creating.*

When Terraform finishes, it prints `Apply complete!` in green:

<a class="shot" href="images/06-apply-complete.jpg"><img src="images/06-apply-complete.jpg" alt="Terraform: Apply complete, 26 added" style="width:75%" loading="lazy"></a>

*No error, and nothing destroyed.*

The cluster is now `Active` in the console:

<a class="shot" href="images/07-eks-active.jpg"><img src="images/07-eks-active.jpg" alt="EKS console: cluster demo-eks, status Active" style="width:100%" loading="lazy"></a>

*EKS, Clusters, demo-eks.*

Terraform also created the three machines. Look in **EC2**, then **Instances**:

<a class="shot" href="images/08-ec2.jpg"><img src="images/08-ec2.jpg" alt="EC2 console: three worker-node instances running" style="width:100%" loading="lazy"></a>

*Three t3.medium machines, one in each zone.*

And the permissions, in **IAM**, then **Roles**:

<a class="shot" href="images/05-iam-role.jpg"><img src="images/05-iam-role.jpg" alt="IAM console: role eksClusterRole" style="width:100%" loading="lazy"></a>

*The role that allows EKS to work in your account.*

### Step 3.5: Check the cluster

Connect `kubectl`, the Kubernetes command line, to your new cluster, then list the machines:

```bash
aws eks update-kubeconfig --region us-east-1 --name demo-eks
kubectl get nodes
```

You should see three machines, all `Ready`:

<a class="shot" href="images/09-nodes-ready.jpg"><img src="images/09-nodes-ready.jpg" alt="kubectl get nodes: three nodes Ready" style="width:75%" loading="lazy"></a>

*A node name contains its private IP address, so your names will be different.*

Now check that Kubernetes can create disks:

```bash
kubectl get storageclass
```

`ebs-csi-default-sc` must be marked `(default)`:

<a class="shot" href="images/12-storageclass.jpg"><img src="images/12-storageclass.jpg" alt="kubectl get storageclass: ebs-csi-default-sc is the default" style="width:100%" loading="lazy"></a>

*The first line is the one our database will use.*

The add-on that creates the disks is also visible in the console: **EKS**, **demo-eks**, **Add-ons**.

<a class="shot" href="images/11-addon.jpg"><img src="images/11-addon.jpg" alt="EKS console: Amazon EBS CSI Driver add-on, Active" style="width:100%" loading="lazy"></a>

*The EBS CSI driver is Active.*

Now open **Compute** in the same menu. You see three nodes, but **Node groups (0)**. This is normal: our own Auto Scaling group manages the machines, not EKS. They are called *self-managed nodes*.

<a class="shot" href="images/10-nodes-console.jpg"><img src="images/10-nodes-console.jpg" alt="EKS console: three nodes Ready, zero node groups" style="width:100%" loading="lazy"></a>

*Three nodes Ready, and no node group.*

## Part 4: Deploy the voting app

### Step 4.1: Understand the app

The app is the public [Docker example voting app](https://github.com/dockersamples/example-voting-app). Visitors choose between cats and dogs. Four components work together:

<a class="shot" href="images/eks-vote-journey.svg"><img src="images/eks-vote-journey.svg" alt="The journey of one vote: visitor, vote, redis, worker, db, EBS disk" style="width:100%" loading="lazy"></a>

### Step 4.2: Create the namespace and the password

A **namespace** is a folder that keeps the app separate from the rest. A **Secret** stores the database user and password.

```bash
kubectl create namespace vote
kubectl create secret generic db-secret -n vote \
  --from-literal=POSTGRES_USER=postgres \
  --from-literal=POSTGRES_PASSWORD=postgres
```

> The password `postgres` is written inside this sample app, so no other value works. The database is reachable only from inside the cluster. For a real application, use a strong password and never write it in a command or a file.

### Step 4.3: Write the app file

This file describes the four components. Copy and paste the whole block:

```bash
cat > ~/vote-app.yaml <<'EOF'
# ---------- redis: the short-term queue ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: vote
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:alpine
---
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: vote
spec:
  type: ClusterIP
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
---
# ---------- db: the database, with a 1 GiB disk ----------
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: vote
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: postgres
        image: postgres:15-alpine
        env:
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        envFrom:
        - secretRef:
            name: db-secret
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          periodSeconds: 5
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
---
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: vote
spec:
  type: ClusterIP
  selector:
    app: db
  ports:
  - port: 5432
    targetPort: 5432
---
# ---------- worker: moves votes from redis to db ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker
  namespace: vote
spec:
  replicas: 1
  selector:
    matchLabels:
      app: worker
  template:
    metadata:
      labels:
        app: worker
    spec:
      containers:
      - name: worker
        image: dockersamples/examplevotingapp_worker
---
# ---------- vote: the website, 3 copies ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vote
  namespace: vote
spec:
  replicas: 3
  selector:
    matchLabels:
      app: vote
  template:
    metadata:
      labels:
        app: vote
    spec:
      # Spread the 3 copies over the 3 nodes
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: vote
      containers:
      - name: vote
        image: dockersamples/examplevotingapp_vote
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: vote
  namespace: vote
spec:
  type: NodePort
  selector:
    app: vote
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
EOF
```

How the pieces are linked:

| **This line** | **Points to** |
|---|---|
| `selector: app: vote` in the Service | The pods that have the label `app: vote` |
| `secretRef: db-secret` in the database | The Secret from step 4.2 |
| `nodePort: 30080` in the Service | The port opened in the security group in step 3.2 |
| `storage: 1Gi` in the database | A disk created by the EBS CSI add-on from step 3.2 |

### Step 4.4: Deploy and check

```bash
kubectl apply -f ~/vote-app.yaml
kubectl get pods -n vote -o wide
```

After about a minute, you should see six pods, all `Running` and `1/1`. The end of each name is random. `-o wide` also shows on which node each pod runs.

Check that the components talk to each other:

```bash
kubectl logs -n vote deploy/worker --tail=5
```

<a class="shot" href="images/13-pods-terminal.jpg"><img src="images/13-pods-terminal.jpg" alt="Six pods Running, and the worker logs" style="width:100%" loading="lazy"></a>

*The six pods, then the worker logs.*

`Waiting for db` is normal at the start: the worker is faster than the database. What matters is `Connected to db` and `Found redis`.

Check the disk and the services:

```bash
kubectl get pvc,svc -n vote
```

The disk `data-db-0` must be `Bound`, and the service `vote` must show `80:30080/TCP`.

<a class="shot" href="images/14-pvc-svc.jpg"><img src="images/14-pvc-svc.jpg" alt="kubectl get pvc and svc: disk Bound, vote on port 30080" style="width:100%" loading="lazy"></a>

*The disk is Bound, and only the service vote has a NodePort.*

The same pods in the console: **EKS**, **demo-eks**, **Resources**, **Pods**, then filter on the namespace `vote`.

<a class="shot" href="images/15-pods-console.jpg"><img src="images/15-pods-console.jpg" alt="EKS console: pods of the namespace vote, Running" style="width:100%" loading="lazy"></a>

*The pods of the voting app. The list continues below.*

### Step 4.5: Open the website

This command finds the public address of each node and tests it:

```bash
for ip in $(kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'); do
  echo "http://$ip:30080 -> $(curl -s -o /dev/null -w '%{http_code}' http://$ip:30080)"
done
```

You should see three addresses, each with the code `200`, which means "OK":

<a class="shot" href="images/16-urls.jpg"><img src="images/16-urls.jpg" alt="Three addresses answer with code 200" style="width:55%" loading="lazy"></a>

*The addresses in this screenshot are replaced with examples.*

Open one of **your** addresses in your browser, with `http://` and not `https://`. The **Cats vs Dogs** page appears. Your cluster works.

<a class="shot" href="images/17-vote-page.jpg"><img src="images/17-vote-page.jpg" alt="The voting page: Cats or Dogs" style="width:55%" loading="lazy"></a>

*The voting page. Click Cats or Dogs to vote.*

## Part 5: Understand the network

**Why do all three addresses work?** A NodePort opens the same port on every node. You can enter through any of them, and Kubernetes sends you to one of the three `vote` pods.

**Why are the nodes in three subnets?** A subnet lives in one zone only. With one machine per zone, two machines keep running if one zone fails.

**Is the app fully protected, then?** No. The database has one copy, and its disk stays in one zone. This is a lab, not a production design.

**Where do the public addresses come from?** AWS gives one to each machine when it starts. The machine only knows its private address, and the Internet gateway translates between the two, like a 1:1 NAT.

You will meet three families of addresses:

| **Address** | **Used by** | **Reachable from** |
|---|---|---|
| `172.31.x.x` | Nodes and pods | Inside the VPC |
| `10.100.x.x` | Kubernetes Services | Inside the cluster only. They are virtual |
| Public IP | Nodes | The Internet, on the ports you opened |

In the AWS console, open **VPC**, then **Your VPCs**, click your VPC, and look at the **Resource map**. It draws the links between your subnets and your route table:

<a class="shot" href="images/18-vpc-map.jpg"><img src="images/18-vpc-map.jpg" alt="VPC console: resource map with subnets and route table" style="width:100%" loading="lazy"></a>

*One VPC, one subnet per zone, one route table for all of them.*

To see your own subnets and routes:

```bash
VPC=$(aws eks describe-cluster --name demo-eks --query cluster.resourcesVpcConfig.vpcId --output text)
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[].[AvailabilityZone,CidrBlock]' --output table
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId]' --output table
```

<a class="shot" href="images/19-routes.jpg"><img src="images/19-routes.jpg" alt="List of subnets and the two routes" style="width:65%" loading="lazy"></a>

*The same information in the terminal, in a shorter format. The two routes are in the red box.*

The route table has two lines to remember: `172.31.0.0/16` goes to `local`, so the subnets can reach each other, and `0.0.0.0/0` goes to the Internet gateway (`igw-...`).

## Part 6: Delete everything

Do not skip this part: AWS charges you until the resources are gone. **The order matters.** Delete the app first, so that Kubernetes can remove its disk, then the cluster. The votes are lost.

**1. Delete the app:**

```bash
kubectl delete namespace vote
```

**2. Check that the disk is gone:**

```bash
kubectl get pv
```

Repeat this command until it answers `No resources found`.

**3. Delete the cluster:**

```bash
cd ~/eks-lab/eks
terraform destroy
```

<a class="shot" href="images/20-destroy.jpg"><img src="images/20-destroy.jpg" alt="Terraform destroy asks for confirmation" style="width:72%" loading="lazy"></a>

*Terraform shows how many objects it will delete, and asks you to confirm.*

Type `yes`. At the end, you should see `Destroy complete!`.

**4. Look one last time** in the AWS console, in `us-east-1`: **EKS** shows no cluster, and in **EC2** the machines are `Terminated` and no volume from this lab is left.

## If something goes wrong

The first two problems are real ones from my lab.

| **What you see** | **Cause** | **Solution** |
|---|---|---|
| Three machines in EC2, but no node in EKS | The machines are not allowed to join | Check the access entry in `lab-extras.tf` |
| `authentication mode must be set to one of [API, API_AND_CONFIG_MAP]` | The cluster is still in `CONFIG_MAP` mode | Run the `sed` command of step 3.2, then `terraform apply` |
| The database pod stays `Pending` | Kubernetes cannot create the disk | Check that the EBS CSI add-on is `Active` in **EKS**, **Add-ons** |
| The website does not answer | Port 30080 is closed, or the browser uses `https://` | Check rule 3 in `lab-extras.tf`, and use `http://` |
| `terraform: command not found` | CloudShell was closed and opened again | Run the three lines at the end of step 2.3 |
| `not authorized to perform: iam:DeletePolicy` in the KodeKloud playground | The playground forbids this action | Nothing to do: the playground is deleted when its time is over |

This is what the second problem looks like in the terminal:

<a class="shot" href="images/21-auth-error.jpg"><img src="images/21-auth-error.jpg" alt="Error: the authentication mode must be API or API_AND_CONFIG_MAP" style="width:100%" loading="lazy"></a>

*The end of the message gives the solution.*

For any other pod problem, use these three commands in this order:

```bash
kubectl get pods -A                          # which pod has a problem?
kubectl describe pod POD-NAME -n vote        # why? read the Events at the end
kubectl logs POD-NAME -n vote                # what does the app say?
```

## About this lab

I ran this lab on 23 December 2026 with Kubernetes 1.37, Terraform 1.5.7 and the AWS provider 6.75.0. For this guide I made it simpler: the changes to the cluster are grouped in one file, and the app is deployed with `kubectl`. In my lab, Terraform deployed the same components.

To go further:

- [Amazon EKS user guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [Terraform tutorials for AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)
- [Docker example voting app](https://github.com/dockersamples/example-voting-app)
