# Submission — Kubernetes and Amazon EKS

Copy this template to `cc-lab-YOUR_ID/kubernetes/README.md` in your own repository. Follow [the instructions](kubernetes-instruction.md). Put your screenshots in `kubernetes/images/`, your application files in `kubernetes/app/` and your YAML files in `kubernetes/k8s/`.

- **Student name: PHOLL CHANPHAYUK**
- **Student ID: e20220554**
- **Learner Lab user name: PHOLL CHANPHAYUK**
- **Date completed: 25-12-2026**

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![Docker Desktop with tickets-web, 3/3 pods](images/01-local-cluster.png)

## 2. Version 1 in the browser

![Campus Tickets v1 with my student ID](images/02-local-v1.png)

## 3. Self-healing

![The deleted pod and its replacement](images/03-self-healing.png)

## 4. Version 2 in the browser

![Campus Tickets v2 with my student ID](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![tickets-eks, Active](images/05-eks-cluster.png)

## 6. Image in ECR

![ECR repository tickets-web with the image v2](images/06-ecr-image.png)

## 7. Nodes

![Two nodes, Ready](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://a6177b6a3206247bea4d059aac0537cb-623223520.us-east-1.elb.amazonaws.com:808`
- **Tested by:** 6, 7 of 7

![The load balancer with the DNS name of my web address](images/08-load-balancer.png)

## 9. High availability

![The pods before and after the node was drained](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. You deleted a pod and a new one appeared. Which Kubernetes object made that happen, and how did it know that a pod was missing?  

=> It replaces the pod through ReplicaSet. we set 3 so if it count less than, it will create more until 3.

2. You scaled to five pods, but after you applied version 2 there were three. Why? What should you change to keep five?  

=> we use command kubectl scale to change the scale but in file, its still replicas:3 and when we do kubectl, it will match with the file so we should change the file to keep 5.

3. The site kept answering during the update to version 2. Explain the part of the `readinessProbe` in this.  
   
=> A new pod get traffic only after /whoami answers. Old pod stay until it answers.

4. `service.yaml` is the same file in both parts. What did it create on your computer, and what did it create on AWS?

=> local pc, it created a k3d's built-in load balancer at localhost:8080 and in aws, it created a ec2 load balancer with public dns.

5. Compare EKS with the ECS service on Fargate from Lab 9. Name one thing you had to manage in this lab that Fargate managed for you, and one advantage of using Kubernetes.

=> With fargate, i had to give container and it runs. with this lab, we set the to use t3.medium and managed the nodes ourselves. One advantage of Kubernetes is that the same YAML files work on my PC and on AWS.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [x] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted.
- [x] ECR repository `tickets-web` deleted.
- [x] No EC2 instance is running.
- [x] Local application deleted and the Docker Desktop cluster stopped.