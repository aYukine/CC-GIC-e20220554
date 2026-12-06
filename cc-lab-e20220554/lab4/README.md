# Cloud Lab 4 Submission — Amazon VPC

Copy this template to `cc-lab-YOUR_ID/lab4/README.md` in your own repository. Follow [the instructions](lab4-instruction.md). Put your screenshots in `lab4/images/` with the file names below.

- **Student name: PHOLL CHANPHAYUK**
- **Student ID: e20220554**
- **Learner Lab user name: PHOLL_CHANPHAYUK**
- **Date completed: 07-12-2026**

---

## VPC and internet gateway

![lab4-vpc](images/01-vpc.png)

![Internet gateway attached](images/02-internet-gateway.png)

## Public subnet

![Public subnet](images/03-public-subnet.png)

![Public route table](images/04-public-route-table.png)

![EC2 instance in the public subnet](images/05-ec2-public.png)

![Internet test from the public subnet](images/06-test-public.png)

## Private subnet

![Private subnet](images/07-private-subnet.png)

![NAT gateway](images/08-nat-gateway.png)

![Private route table](images/09-private-route-table.png)

![EC2 instance in the private subnet](images/10-ec2-private.png)

![Internet test from the private subnet](images/11-test-private.png)

---

## Questions

1. The VPC is `10.0.0.0/24` and the subnets are `10.0.0.0/25` and `10.0.0.128/25`. How many IP addresses does each block contain, and why do the two subnets not overlap?  
> each subnets contain 128 IPs. They don't overlap because VPC has 256 and each subnet has 128 each (123 usable because AWS took 5) one range from 10.0.0.0-10.0.0.127 and another is 10.0.0.128-10.0.0.255.  

2. Both subnets are in the same VPC. What exactly makes `lab4-public-subnet` public and `lab4-private-subnet` private?  
> Because route table. public subnet send 0.0.0.0/0 to internet gateway public subnet allowing direct internet access whereas private subnet route through a NAT gateway.  

3. Why is the NAT gateway placed in the **public** subnet and not in the private one?  
> NAT gateway is placed in public subnet because we need the NAT gateway to be able to access to the internet so our private subnet can access the internet too.  

4. `lab4-ec2-02` has no public IP address. Can someone on the internet open a connection to it? Can it download updates? Explain both answers.
> Someone on the internet cannot connect to it directly because it sit under a NAT. It can download updates because it have internet access through the NAT. basically every connection must start from it when it is under NAT. It's like home wifi under CGNAT.

5. You tested internet access with Systems Manager instead of SSH. Why did the instances need `LabInstanceProfile` for this?  
> Because the instance need permission to do that and LabInstanceProfile has that permission.  

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] `lab4-vpc` deleted.