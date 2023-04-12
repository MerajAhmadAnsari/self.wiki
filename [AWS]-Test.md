# ELB
* ELB is HA component managed by AWS while DevOps LB HA will be managed by DevOps person(tough task)
## Application ELB
* better for web app, operates at request level, supports TLS termination and advanced routing
* latency ~400ms
## Network ELB
* very high performant with low latency, connection level, handles million of records
* operates at layer 4(TCP/UDP)
* millions of request handling 
* latency ~100ms
* one static ip per AZ and supports assigning elastic IP to support whitelisting
* target groups can be ec2 instances, private ip addresses machines and it can sit in front of ALB
* not covered in free tier

## Gateway LB
* deploy, scale and manage a fleet of 3rd party network virtual appliances in AWS(e.g. firewalls, intrusion detection, deep packet inspection etc)., Idea is to do cross check of network traffic first and then forward it to target groups
* operates at layer 3(IP)
* Uses GENEVE protocol on port 6081
* target groups can be EC2 instances, private ips

## Classic ELB
* built for EC2 classic environment, operates at request level and connection level. not used now

# Sticky sessions(session affinity)
* stick user session to specific ec2 instances
* works for CLB, ALB and NLB

# ELB zones






