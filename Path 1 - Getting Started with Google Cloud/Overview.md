# Overview

 Jump into the world of Google Cloud with this Getting Started learning path. Get started with Google Cloud training by completing this learning path that introduces you to the fundamentals of Google Cloud. This learning path guides you through a curated collection of on-demand courses, labs, and skill badges that provide you with real-world, hands-on experience in Google Cloud. Once you complete the path, check out our catalog for 700+ labs and courses to keep going on your professional journey

## Implement Load Balancing on Compute Engine: Challenge Lab

### Task 1. Create multiple web server instances

For this task, you need to create three Compute Engine VM instances using the configuration that follows, install Apache on them, and then add a firewall rule www-firewall-network-lb that allows HTTP traffic to reach the instances.

Note: Make sure all the instances are under the default network.

    Set the following values, leaving all others at their defaults:
    
    Property 	Value (type value or select option as specified)
    VM Instance -1 	web1
    VM Instance -2 	web2
    VM Instance -3 	web3
    Region 	____
    Zone 	____
    Series 	E2
    Machine type 	e2-small
    Tags 	network-lb-tag
    image-family 	debian-12
    image-project 	debian-cloud

    Use the following script for installing Apache on each server (updating web-number such as web1 or web2 or web3 as per the instance's name):

    #!/bin/bash
    apt-get update
    apt-get install apache2 -y
    service apache2 restart
    echo "<h3>Web Server: web-number</h3>" | tee /var/www/html/index.html

    Copied!

Note: You can verify that each instance is running with curl, replacing [IP_ADDRESS] with the IP address for each of your VMs:

   curl http://[IP_ADDRESS]

Copied!
If it doesn't work, try resetting the VM.

```python

  gcloud compute instances create www1 \
    --zone=Zone \
    --tags=network-lb-tag \
    --machine-type=e2-small \
    --image-family=debian-11 \
    --image-project=debian-cloud \
    --metadata=startup-script='#!/bin/bash
      apt-get update
      apt-get install apache2 -y
      service apache2 restart
      echo "
<h3>Web Server: www1</h3>" | tee /var/www/html/index.html'

```

Run the following to list your instances. You'll see their IP addresses in the EXTERNAL_IP column:

```text
gcloud compute instances list
```

#### Create a firewall rule to allow external traffic to the VM instances:

gcloud compute firewall-rules create www-firewall-network-lb \
    --target-tags network-lb-tag --allow tcp:80

### Task 2. Configure the load balancing service

For this task, you need to create the resources that support the load balancing service.

    Set the following values, leaving all others at their defaults:
    Property 	Value (type value or select option as specified)
    Static external IP 	network-lb-ip-1
    Target-pool 	www-pool
    Ports 	80

    Once the load balancing service is configured, start sending traffic to the forwarding rule and watch the traffic be dispersed to different instances.

    Click Check my progress to verify the objective.
