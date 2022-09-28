# ELB
* ELB is HA component managed by AWS while DevOps LB HA will be managed by DevOps person(tough task)
## Application ELB
* better for web app, operates at request level, supports TLS termination and advanced routing
## Network ELB
* very high performant with low latency, connection level, handles million of records
## Classic ELB
* built for EC2 classic environment, operates at request level and connection level
## ELB components
* listener
* target groups
* rules
* Health checks
# ELB schema
## Internet facing ELB
* available publicly over internet with public DNS name
* has both public and internal ip address so over the public IP it will receives the request and then forward it to target group by using internal ip
## Internal facing ELB
* Target only with internal ip

# ELB zones






