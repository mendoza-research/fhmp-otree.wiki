
### Step 1: Connect to oTree server via ssh

Note that `jh-otree-fhmp-server.pem` file is required. 

```ssh -i "jh-otree-fhmp-server.pem" ubuntu@18.223.11.126```

### Step 2: Download Jenkins

For latest stable version of Jenkins, refer to [https://jenkins.io/download/](https://jenkins.io/download/).

```bash
wget https://pkg.jenkins.io/debian-stable/binary/jenkins_2.176.1_all.deb
```

