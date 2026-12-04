# Midterm Practical Exam — Variant 10 (Warm-Standby Failover with an Elastic IP and EBS)

- **Student name: PHOLL CHANPHAYUK**
- **Student ID: e20220554**
- **Learner Lab user name: PHOLL CHANPHAYUK**
- **Elastic IP address: 32.199.50.133**
- **Date completed: 04-12-2026**

## 1. Custom VPC

![ha-vpc subnet and route table](images/01-ha-vpc-subnet.png)

## 2. Data Volume on the Primary

![site-data mounted by UUID on web-primary](images/02-primary-volume-mounted.png)

## 3. Elastic IP on the Primary

![site-eip on web-primary](images/03-eip-on-primary.png)
![Notices served by web-primary](images/04-notices-from-primary.png)

## 4. Failover

![Primary stopped, volume on web-standby](images/05-volume-moved.png)
![site-eip on web-standby](images/06-eip-on-standby.png)
![Same notices served by web-standby](images/07-notices-from-standby.png)

## 5. Reboot Test

![Volume mounted after reboot](images/08-standby-after-reboot.png)

## 6. README Question

**Why us-east-1a, and what if the whole Availability Zone were lost (1–3 sentences):**
because EBS can only exist in one availability zone so we create all within the same zone, elastic IP is regional so it can move freely. if us-east-1a AZ were lost, I need to recover from EBS snapshot because it's stored regionally and then manually create server and volume in different zone.

## Clean-Up Confirmation

- [X] `site-eip` released, `web-standby`, `web-primary`, `site-data`, `site-sg`, `ha-igw`, and `ha-vpc` deleted.
