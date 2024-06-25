# gcp
## MySQL Import
### From AWS to GCP
Run tunnel to RDS
Connect via SQL Workbench - single transaction with Schema
```
Running: mysqldump.exe --defaults-file="..tmpxdhx4_.cnf"  --host=127.0.0.1 --protocol=tcp --user=o... --set-gtid-purged=OFF --hex-blob=TRUE --port=3406 --default-character-set=utf8 --single-transaction=TRUE --skip-triggers "biometric"
```

Import
- https://cloud.google.com/sql/docs/mysql/import-export/import-export-sql#gcloud

## GCP Default Docker Container
```
gcloud compute instances create-with-container instance-20240227-002215 --project=cuda-old --zone=us-central1-a --machine-type=e2-medium --network-interface=address=34.69.213.211,network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default --maintenance-policy=MIGRATE --provisioning-model=STANDARD --service-account=196717963363-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/cloud-platform --image=projects/cos-cloud/global/images/cos-stable-109-17800-147-15 --boot-disk-size=10GB --boot-disk-type=pd-balanced --boot-disk-device-name=instance-20240227-002215 --container-image=obrienlabs/magellan-nbi:0.0.3-ia64 --container-restart-policy=always --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring --labels=goog-ec-src=vm_add-gcloud,container-vm=cos-stable-109-17800-147-15

Just need to expose the ports
michael@instance-20240227-002215 ~ $ docker ps -a
CONTAINER ID   IMAGE                                COMMAND                  CREATED             STATUS             PORTS     NAMES
d56ed6dbcdde   obrienlabs/magellan-nbi:0.0.3-ia64   "java -Djava.securit…"   About an hour ago   Up About an hour             klt-instance-20240227-002215-mdvq
michael@instance-20240227-002215 ~ $ docker exec -it d56ed6dbcdde bash
root@instance-20240227-002215:/# curl http://127.0.0.1:8080/nbi/api
{"id":1,"content":"PASS remoteAddr: 127.0.0.1 localAddr: 127.0.0.1 remoteHost: 127.0.0.1 serverName: 127.0.0.1"}root@instance-20240227-002215:/# 


stop and restart
michael@instance-20240227-002215 ~ $ docker run --name magellan -d -p 80:8080 obrienlabs/magellan-nbi:0.0.3-ia64 
d126be243fa0525de04bf7d4a60cb734d9159233e380e3b58d1521ab5671f9f9
michael@instance-20240227-002215 ~ $ docker ps
CONTAINER ID   IMAGE                                COMMAND                  CREATED         STATUS         PORTS                                   NAMES
d126be243fa0   obrienlabs/magellan-nbi:0.0.3-ia64   "java -Djava.securit…"   3 seconds ago   Up 2 seconds   0.0.0.0:80->8080/tcp, :::80->8080/tcp   magellan
michael@instance-20240227-002215 ~ $ 

michael@instance-20240227-002215 ~ $ curl http://127.0.0.1/nbi/api
{"id":1,"content":"PASS remoteAddr: 172.17.0.1 localAddr: 172.17.0.2 remoteHost: 172.17.0.1 serverName: 127.0.0.1"}


open up the firewall to instances not just tags
{
  "allowed": [
    {
      "IPProtocol": "tcp",
      "ports": [
        "80"
      ]
    }
  ],
  "creationTimestamp": "2023-11-30T10:27:00.856-08:00",
  "description": "",
  "direction": "INGRESS",
  "disabled": false,
  "enableLogging": false,
  "id": "1173403927618874651",
  "kind": "compute#firewall",
  "logConfig": {
    "enable": false
  },
  "name": "default-allow-http",
  "network": "projects/cuda-old/global/networks/default",
  "priority": 1000,
  "selfLink": "projects/cuda-old/global/firewalls/default-allow-http",
  "sourceRanges": [
    "0.0.0.0/0"
  ],
  "targetTags": [
    "http-server"
  ]
}
```
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/eeeb5563-b4e5-48b0-b72a-75a82bc71f7f)

## swagger
![image](https://github.com/ObrienlabsDev/blog/assets/24765473/23f66762-a90b-437d-a350-19f07b611ee4)

# AWS
## AWS Linux
### Install docker on AWS Linux
```
[ec2-user@ip-172-31-20-163 ~]$ docker ps
-bash: docker: command not found
[ec2-user@ip-172-31-20-163 ~]$ sudo yum update
Last metadata expiration check: 9:20:47 ago on Sun Dec 31 16:50:32 2023.
Dependencies resolved.
Nothing to do.
Complete!
[ec2-user@ip-172-31-20-163 ~]$ sudo yum search docker
Last metadata expiration check: 9:21:01 ago on Sun Dec 31 16:50:32 2023.
============================================================================================== Name Exactly Matched: docker ===============================================================================================
docker.x86_64 : Automates deployment of containerized applications
================================================================================================= Summary Matched: docker =================================================================================================
amazon-ecr-credential-helper.x86_64 : Amazon ECR Docker Credential Helper
ecs-service-connect-agent.x86_64 : ECS Service Connect Agent containing the proxy docker image
nerdctl.x86_64 : nerdctl is a Docker-compatible CLI for containerd.
oci-add-hooks.x86_64 : Injects OCI hooks as a Docker runtime
[ec2-user@ip-172-31-20-163 ~]$ ^[[200~sudo yum info docker~
-bash: $'\E[200~sudo': command not found
[ec2-user@ip-172-31-20-163 ~]$ sudo yum info docker
Last metadata expiration check: 9:21:26 ago on Sun Dec 31 16:50:32 2023.
Available Packages
Name         : docker
Version      : 24.0.5
Release      : 1.amzn2023.0.3
Architecture : x86_64
Size         : 42 M
Source       : docker-24.0.5-1.amzn2023.0.3.src.rpm
Repository   : amazonlinux
Summary      : Automates deployment of containerized applications
URL          : http://www.docker.com
License      : ASL 2.0 and MIT and BSD and MPLv2.0 and WTFPL
Description  : Docker is an open-source engine that automates the deployment of any
             : application as a lightweight, portable, self-sufficient container that will
             : run virtually anywhere.
             :
             : Docker containers can encapsulate any payload, and will run consistently on
             : and between virtually any server. The same container that a developer builds
             : and tests on a laptop will run at scale, in production*, on VMs, bare-metal
             : servers, OpenStack clusters, public instances, or combinations of the above.

[ec2-user@ip-172-31-20-163 ~]$ sudo yum install docker
Last metadata expiration check: 9:21:49 ago on Sun Dec 31 16:50:32 2023.
Dependencies resolved.
===========================================================================================================================================================================================================================
 Package                                                     Architecture                                Version                                                    Repository                                        Size
===========================================================================================================================================================================================================================
Installing:
 docker                                                      x86_64                                      24.0.5-1.amzn2023.0.3                                      amazonlinux                                       42 M
Installing dependencies:
 containerd                                                  x86_64                                      1.7.2-1.amzn2023.0.4                                       amazonlinux                                       34 M
 iptables-libs                                               x86_64                                      1.8.8-3.amzn2023.0.2                                       amazonlinux                                      401 k
 iptables-nft                                                x86_64                                      1.8.8-3.amzn2023.0.2                                       amazonlinux                                      183 k
 libcgroup                                                   x86_64                                      3.0-1.amzn2023.0.1                                         amazonlinux                                       75 k
 libnetfilter_conntrack                                      x86_64                                      1.0.8-2.amzn2023.0.2                                       amazonlinux                                       58 k
 libnfnetlink                                                x86_64                                      1.0.1-19.amzn2023.0.2                                      amazonlinux                                       30 k
 libnftnl                                                    x86_64                                      1.2.2-2.amzn2023.0.2                                       amazonlinux                                       84 k
 pigz                                                        x86_64                                      2.5-1.amzn2023.0.3                                         amazonlinux                                       83 k
 runc                                                        x86_64                                      1.1.7-1.amzn2023.0.3                                       amazonlinux                                      3.0 M

Transaction Summary
===========================================================================================================================================================================================================================
Install  10 Packages

Total download size: 80 M
Installed size: 306 M
Is this ok [y/N]: y
Downloading Packages:
(1/10): libnftnl-1.2.2-2.amzn2023.0.2.x86_64.rpm                                                                                                                                           1.2 MB/s |  84 kB     00:00
(2/10): pigz-2.5-1.amzn2023.0.3.x86_64.rpm                                                                                                                                                 1.2 MB/s |  83 kB     00:00
(3/10): runc-1.1.7-1.amzn2023.0.3.x86_64.rpm                                                                                                                                                29 MB/s | 3.0 MB     00:00
(4/10): libcgroup-3.0-1.amzn2023.0.1.x86_64.rpm                                                                                                                                            1.8 MB/s |  75 kB     00:00
(5/10): libnfnetlink-1.0.1-19.amzn2023.0.2.x86_64.rpm                                                                                                                                      2.4 MB/s |  30 kB     00:00
(6/10): iptables-nft-1.8.8-3.amzn2023.0.2.x86_64.rpm                                                                                                                                       4.8 MB/s | 183 kB     00:00
(7/10): iptables-libs-1.8.8-3.amzn2023.0.2.x86_64.rpm                                                                                                                                      7.6 MB/s | 401 kB     00:00
(8/10): libnetfilter_conntrack-1.0.8-2.amzn2023.0.2.x86_64.rpm                                                                                                                             2.8 MB/s |  58 kB     00:00
(9/10): docker-24.0.5-1.amzn2023.0.3.x86_64.rpm                                                                                                                                             54 MB/s |  42 MB     00:00
(10/10): containerd-1.7.2-1.amzn2023.0.4.x86_64.rpm                                                                                                                                         34 MB/s |  34 MB     00:00
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                                                                                                       69 MB/s |  80 MB     00:01
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                                                                                                                                                                   1/1
  Installing       : runc-1.1.7-1.amzn2023.0.3.x86_64                                                                                                                                                                 1/10
  Installing       : containerd-1.7.2-1.amzn2023.0.4.x86_64                                                                                                                                                           2/10
  Running scriptlet: containerd-1.7.2-1.amzn2023.0.4.x86_64                                                                                                                                                           2/10
  Installing       : libnfnetlink-1.0.1-19.amzn2023.0.2.x86_64                                                                                                                                                        3/10
  Installing       : libnetfilter_conntrack-1.0.8-2.amzn2023.0.2.x86_64                                                                                                                                               4/10
  Installing       : iptables-libs-1.8.8-3.amzn2023.0.2.x86_64                                                                                                                                                        5/10
  Installing       : libcgroup-3.0-1.amzn2023.0.1.x86_64                                                                                                                                                              6/10
  Installing       : pigz-2.5-1.amzn2023.0.3.x86_64                                                                                                                                                                   7/10
  Installing       : libnftnl-1.2.2-2.amzn2023.0.2.x86_64                                                                                                                                                             8/10
  Installing       : iptables-nft-1.8.8-3.amzn2023.0.2.x86_64                                                                                                                                                         9/10
  Running scriptlet: iptables-nft-1.8.8-3.amzn2023.0.2.x86_64                                                                                                                                                         9/10
  Running scriptlet: docker-24.0.5-1.amzn2023.0.3.x86_64                                                                                                                                                             10/10
  Installing       : docker-24.0.5-1.amzn2023.0.3.x86_64                                                                                                                                                             10/10
  Running scriptlet: docker-24.0.5-1.amzn2023.0.3.x86_64                                                                                                                                                             10/10
Created symlink /etc/systemd/system/sockets.target.wants/docker.socket → /usr/lib/systemd/system/docker.socket.

  Verifying        : runc-1.1.7-1.amzn2023.0.3.x86_64                                                                                                                                                                 1/10
  Verifying        : libnftnl-1.2.2-2.amzn2023.0.2.x86_64                                                                                                                                                             2/10
  Verifying        : pigz-2.5-1.amzn2023.0.3.x86_64                                                                                                                                                                   3/10
  Verifying        : docker-24.0.5-1.amzn2023.0.3.x86_64                                                                                                                                                              4/10
  Verifying        : libcgroup-3.0-1.amzn2023.0.1.x86_64                                                                                                                                                              5/10
  Verifying        : libnfnetlink-1.0.1-19.amzn2023.0.2.x86_64                                                                                                                                                        6/10
  Verifying        : containerd-1.7.2-1.amzn2023.0.4.x86_64                                                                                                                                                           7/10
  Verifying        : iptables-nft-1.8.8-3.amzn2023.0.2.x86_64                                                                                                                                                         8/10
  Verifying        : iptables-libs-1.8.8-3.amzn2023.0.2.x86_64                                                                                                                                                        9/10
  Verifying        : libnetfilter_conntrack-1.0.8-2.amzn2023.0.2.x86_64                                                                                                                                              10/10

Installed:
  containerd-1.7.2-1.amzn2023.0.4.x86_64              docker-24.0.5-1.amzn2023.0.3.x86_64        iptables-libs-1.8.8-3.amzn2023.0.2.x86_64  iptables-nft-1.8.8-3.amzn2023.0.2.x86_64  libcgroup-3.0-1.amzn2023.0.1.x86_64
  libnetfilter_conntrack-1.0.8-2.amzn2023.0.2.x86_64  libnfnetlink-1.0.1-19.amzn2023.0.2.x86_64  libnftnl-1.2.2-2.amzn2023.0.2.x86_64       pigz-2.5-1.amzn2023.0.3.x86_64            runc-1.1.7-1.amzn2023.0.3.x86_64

Complete!
[ec2-user@ip-172-31-20-163 ~]$ sudo usermod -a -G docker ec2-user
[ec2-user@ip-172-31-20-163 ~]$ id ec2-user
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal),992(docker)
[ec2-user@ip-172-31-20-163 ~]$ newgrp docker
[ec2-user@ip-172-31-20-163 ~]$ sudo systemctl enable docker.service
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service → /usr/lib/systemd/system/docker.service.
[ec2-user@ip-172-31-20-163 ~]$ sudo systemctl start docker.service
[ec2-user@ip-172-31-20-163 ~]$ sudo systemctl status docker.service
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: disabled)
     Active: active (running) since Mon 2024-01-01 02:13:54 UTC; 11s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
    Process: 40050 ExecStartPre=/bin/mkdir -p /run/docker (code=exited, status=0/SUCCESS)
    Process: 40051 ExecStartPre=/usr/libexec/docker/docker-setup-runtimes.sh (code=exited, status=0/SUCCESS)
   Main PID: 40052 (dockerd)
      Tasks: 8
     Memory: 36.0M
        CPU: 313ms
     CGroup: /system.slice/docker.service
             └─40052 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock --default-ulimit nofile=32768:65536

Jan 01 02:13:53 ip-172-31-20-163.ec2.internal systemd[1]: Starting docker.service - Docker Application Container Engine...
Jan 01 02:13:53 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:53.636211367Z" level=info msg="Starting up"
Jan 01 02:13:53 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:53.696439185Z" level=info msg="Loading containers: start."
Jan 01 02:13:54 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:54.063614349Z" level=info msg="Loading containers: done."
Jan 01 02:13:54 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:54.139670810Z" level=info msg="Docker daemon" commit=a61e2b4 graphdriver=overlay2 version=24.0.5
Jan 01 02:13:54 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:54.139951537Z" level=info msg="Daemon has completed initialization"
Jan 01 02:13:54 ip-172-31-20-163.ec2.internal dockerd[40052]: time="2024-01-01T02:13:54.181884577Z" level=info msg="API listen on /run/docker.sock"
Jan 01 02:13:54 ip-172-31-20-163.ec2.internal systemd[1]: Started docker.service - Docker Application Container Engine.
[ec2-user@ip-172-31-20-163 ~]$ docker version
Client:
 Version:           24.0.5
 API version:       1.43
 Go version:        go1.20.10
 Git commit:        ced0996
 Built:             Tue Nov 14 00:00:00 2023
 OS/Arch:           linux/amd64
 Context:           default

Server:
 Engine:
  Version:          24.0.5
  API version:      1.43 (minimum version 1.12)
  Go version:       go1.20.10
  Git commit:       a61e2b4
  Built:            Tue Nov 14 00:00:00 2023
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.7.2
  GitCommit:        0cae528dd6cb557f7201036e9f43420650207b58
 runc:
  Version:          1.1.7
  GitCommit:        f19387a6bec4944c770f7668ab51c4348d9c2f38
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

```
# Linux
### Start ssh-agent in git Bash
```
micha@p1gen6 MINGW64 /c/wse_github/obrienlabs
$ eval `ssh-agent`
Agent pid 480
$ ssh-add ~/.ssh/obrienlabs_org_github

or
$ eval $(ssh-agent -s)
Agent pid 1827
$ ssh-add ~/.ssh/obrienlabs_org_github
Identity added: /c/Users/micha/.ssh/obrienlabs_org_github (michael@obrienlabs.org)
$ git push origin main



```
## Linux SSH Agent
```
ssh-add ~/path-tokey
```

# Microsoft
## Azure
### Azure DevOps
see work in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/399
#### ADO Setup
- Get a Microsoft account
- Get an Azure account
- Get an ADO account
- - https://learn.microsoft.com/en-us/azure/devops/organizations/billing/overview?view=azure-devops

#### ADO SSH key
- https://learn.microsoft.com/en-us/azure/devops/repos/git/use-ssh-keys-to-authenticate?view=azure-devops

```
# on mac
ssh-keygen -t rsa -b 4096 -C "mic..yz" 
michaelobrien@mbp7 pbmm-on-gcp-onboarding % cp ado_olxyz.* ~/keys 
michaelobrien@mbp7 pbmm-on-gcp-onboarding % cp ado_olxyz ~/keys       
michaelobrien@mbp7 pbmm-on-gcp-onboarding % chmod 400 ~/keys/ado_olxyz
michaelobrien@mbp7 pbmm-on-gcp-onboarding % ssh-add ~/keys/ado_olxyz
Identity added: /Users/michaelobrien/keys/ado_olxyz (michael@obrienlabs.xyz)
michaelobrien@mbp7 pbmm-on-gcp-onboarding % cat ~/keys/ado_olxyz.pub 

paste to https://dev.azure.com/obrienlabsxyz/_usersSettings/keys
```
<img width="1629" alt="Screenshot 2024-05-27 at 12 14 08" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/93a35fd1-f4b6-475c-899a-2db1f47044a7">


## Upstream Repository Sync
- https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/387

## github (upstream) - to ado repo

```
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git remote add upstream https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding.git 
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git fetch upstream
remote: Enumerating objects: 8, done.
remote: Counting objects: 100% (8/8), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 8 (delta 2), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (8/8), 7.72 KiB | 878.00 KiB/s, done.
From https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding
 * [new branch]      243-tef-retrofit                                               -> upstream/243-tef-retrofit
...
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git merge upstream/main main  
Already up to date.
```
expected - as we just cloned the repo into ADO - however pull in some new changes on the upstream branch
```

michaelobrien@mbp7 pbmm-on-gcp-onboarding % git checkout --track origin/gh399-ado
branch 'gh399-ado' set up to track 'origin/gh399-ado'.
Switched to a new branch 'gh399-ado'


michaelobrien@mbp7 pbmm-on-gcp-onboarding % git remote -v                                                                            
origin	https://obrienlabsxyz@dev.azure.com/obrienlabsxyz/pbmm-on-gcp-onboarding/_git/pbmm-on-gcp-onboarding (fetch)
origin	https://obrienlabsxyz@dev.azure.com/obrienlabsxyz/pbmm-on-gcp-onboarding/_git/pbmm-on-gcp-onboarding (push)
upstream	https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding.git (fetch)
upstream	https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding.git (push)
michaelobrien@mbp7 pbmm-on-gcp-onboarding % vi 0-bootstrap/terraform.example.tfvars                                                  
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git merge upstream/gh399-ado gh399-ado                                                                        
Merge made by the 'ort' strategy.
 0-bootstrap/README-Azure-DevOps.md   | 115 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-----
 0-bootstrap/README.md                |  19 +++++++++++++++++++
 0-bootstrap/terraform.example.tfvars |  18 +++++++++++++++++-
 0-bootstrap/variables.tf             |   7 +++++++
 0-bootstrap/versions.tf              |   7 +++++++
 5 files changed, 160 insertions(+), 6 deletions(-)
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git status
On branch gh399-ado
Your branch is ahead of 'origin/gh399-ado' by 14 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git commit -m "#399 - github to ado upstream merge"
On branch gh399-ado
Your branch is ahead of 'origin/gh399-ado' by 14 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
michaelobrien@mbp7 pbmm-on-gcp-onboarding % git push origin gh399-ado                                                                                     
Enumerating objects: 74, done.
Counting objects: 100% (68/68), done.
Delta compression using up to 10 threads
Compressing objects: 100% (54/54), done.
Writing objects: 100% (54/54), 14.85 KiB | 14.85 MiB/s, done.
Total 54 (delta 40), reused 0 (delta 0), pack-reused 0
remote: Analyzing objects... (54/54) (10 ms)
remote: Validating commits... (14/14) done (1 ms)
remote: Storing packfile... done (89 ms)
remote: Storing index... done (63 ms)
To https://dev.azure.com/obrienlabsxyz/pbmm-on-gcp-onboarding/_git/pbmm-on-gcp-onboarding
   bb6d4e0..bc6bc4c  gh399-ado -> gh399-ado


```
<img width="1463" alt="Screenshot 2024-04-29 at 12 04 05" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/446984cd-3b24-478c-878f-90bc3c9505e7">




# Security
## Home Router
- change default password, update firmware, turn on firewall
## Google
### Google Advanced Protection
- Requires 2 MFA keys
- https://support.google.com/accounts/answer/7519408
## OSX
### Secure by default
## Windows
### User Account Control on
### Windows Defender

# Software
## OSX
- https://developer.apple.com/download/all

# Hardware
#### PCI Express Lanes and GPU performance
- https://www.pugetsystems.com/labs/articles/impact-of-gpu-pci-e-bandwidth-on-content-creation-performance/