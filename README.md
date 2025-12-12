### **DevOps tasks**



* Development team writes a code, QA team creates the test plan, scope of testing, test cases for the code written. **As a DevOps engineer**, you should be able to understand the perspectives and design the process that can speed up the deployment by implementing the agile methodology of dev/test release cycle such as testing QA test cases automatically by integrating the testing tools into CI/CD pipeline. This ensures in identifying the bugs early and improve the quality \& overall SDLC process.



* Learn about Release, Feature, Hotfix and Master branches, and how they are used during a release to customers.



* Mention that you had prepared POC's for Terraform and Ansible integration which is specific for Infra Setup using **SPACELIFT**.



* Mention that your resource layout in AWS follows **Well- Architected Framework pillars**. 

&nbsp;	-> Operational Excellence

&nbsp;	-> Security

&nbsp;	-> Reliability

&nbsp;	-> Performance Efficiency

&nbsp;	-> Cost Optimization



* **DR strategies** are intelligently implemented based on the traffic history, business significance and external factors to the particular microservices. 



* Make sure you mention about using **AWS Trusted Advisor** that identifies opportunities that can save money for users by providing recommendations on **cost optimization** and **detect underutilized resources.**



**Important AWS services:**

* **AWS Config** to assess, audit \& evaluate the configurations of AWS resources.
* **AWS Inspector -** automate security assessment service that identifies unintended network access and vulnerabilities in apps deployed in AWS.

* **AWS Trusted Advisor** that identifies opportunities that can save money for users by providing recommendations on **cost optimization** and **detect underutilized resources.**
* **AWS Shield -** Protection against DDoS
* **AWS GuardDuty -** Intelligent threat protection \& continuous monitoring across all AWS accounts

* **AWS X-Ray -** View end to end performance metrics \& troubleshoot distributed applications, aiding in identifying performance bottlenecks.
* **AWS Security Hub -** Aggregates findings from tools like GuradDuty, Inspector, etc into a single dashboard.
* **An ENI (Elastic Network Interface)** in AWS is a virtual network card that provides an instance with a network connection within a Virtual Private Cloud (VPC). It has a private IP address, a MAC address, and security group settings, and can be detached from one EC2 instance and attached to another, which is useful for failover or management purposes. 
* **AWS IAM Access Analyzer** - Helps identify resources, such as S3 bucket or an IAM roles. It provides visibilities into unintended access to your AWS resources ensuring that access policies are complaint with security best practices. 
* **AWS IAM Credential Report -** Provide information such as the last time an IAM user's password was used and whether MFA is enabled for the user.





#### **Docker:**

* DevOps teams collaborates with dev team while writing dockerfiles. 

&nbsp;	**Note:**Use yamllint to validate yaml files.



* Build the binary of microservices(Golang, Python, Java) locally as mentioned by the developer and validate if the outcome is as expected before you create a docker file and image to containerize the application. 

&nbsp;	**Note:** Study all the attributes of dockerfile used in microservices. 



* docker init can be used to automatically write dockerfile for any languages.



* docker images in an organizations are pushed into private organization registry based on the services like features, frontend, backend etc.,



* In a large organization a dedicated QA team might test the containers separately. 



* Docker compose can be used to create a bridge network between the multiple containers for internal communication and spin up the containers based on priority. 

&nbsp;	**Note:** Study the docker-compose.yaml



* Kubernetes is used to solve the issues of IP address of containers which are ephemeral. Service discovery in microservices is a process that enables services to dynamically locate and communicate with each other by using a central service registry. Instead of hardcoding IP addresses, services register their location with the registry and query it to find the network addresses of other services they need to communicate with, making the system more flexible and scalable. 



#### **Terraform:**

* In an organization, Terraform Enterprise is used for managing the state locking and the providers API. Modules are stored in a GitHub Repo based on the environments(TEST, SVP, PROD). Upon pushing your HCL infra code to GitHub, terraform automatically triggers the run and deploys the services in CSPs. Users are limited with repo access such as QA team will only be given access to QA GitHub repo and TEST AWS Account. 

&nbsp;	**Note**: Study how to integrate Terraform Enterprise with GitHub and AWS



* Terraform backend state file and state locking using DynamoDB.  

&nbsp;	**Note:** Since DynamoDB is priced upon usage, there is a latest effective way using S3 Native State locking
	[Terraform state locking ](https://www.youtube.com/watch?v=MxdvSgoWK7E)-> youtube Link



* While writing terraform HCL code use GitHub copilot for faster recommendations of code syntax.



* Modules are invoked for EKS, ASG clusters from a GitHub Repo that are updated frequently by the DevOps engineers.



* Deploy the module with values to variables defined, IAM Policy attached to EKS and EC2 instances. 

&nbsp;	**Note:** Learn the architecture of EKS cluster



#### **Kubernetes:**

* Connect your EC2 instance to EKS cluster(**Study** about **kubeconfig, context**), make sure you install kubectl, eksctl and aws api before establishing the connection.

&nbsp;	**command**: aws eks update-kubeconfig --region <us-west-2> --name <Cluster\_Name> #This sets up the new context 

&nbsp;		 kubectl config current-context #shows the working context



* **Service Account** gives the permissions to the k8s services to act on other services in the k8s cluster, similar to IAM role in AWS. 

&nbsp;	**Flow:** Create a Role/Cluster Role -> attach the policies -> Use role binding to attach role and a service account



* **User Account** is used to grant the limited access to cluster for a specific user, similar to IAM User in AWS.



* Manifest files such as Deployment.yaml and Service.yaml are the main files written to manage the PODS and its networking for each microservices or can be consolidated into single manifest files. For a customized environment variables for each microservices, DevOps team collaborates with the Dev team. 

&nbsp;	**Note**: Study the syntax/skeleton of the manifest files 



* Types of Services:

&nbsp;	-> Cluster IP

&nbsp;	-> Load balancer

&nbsp;	-> Node Port



* Mention labels, selectors in the specs and templates section(pod spec blocks), and environment variables(env block) related to dependent services in deployment.yaml and initContainers for initialization of containers that must run and complete successfully before the main application containers can start.

&nbsp;	**Reference**: [Deployment.yaml](https://github.com/iam-veeramalla/ultimate-devops-project-demo/blob/abhishek/kubernetes/checkout/deploy.yaml)  



* Disadvantages of LoadBalancer type Service:**CCM**(Cloud Control Manager)

&nbsp;	-> AWS creates a non-declarative type of loadBalancer with ARN(http) as an entry point. 

&nbsp;	-> Any customization of LoadBalancer will be manually done in the AWS console.

&nbsp;	-> If user creates a LoadBalancer type services for all the microservices, then the each individual microservices will have a separate LoadBalancer 	   which leads to higher cost overhead.

&nbsp;	-> Using AWS Loadbalancer limits to usage of AWS ALB and not externals LBs like nginx, F5, envoy.



* Advantages of Ingress:

&nbsp;	-> Declarative(YAML) style of approach.

&nbsp;	-> It used path based and host based routing with the usage of single LB unlike multiple LBs for each microservices.

&nbsp;	-> Cost effective since it uses a limited LB and routes the traffic using path or hostname.

&nbsp;	-> Supports reverse Proxy setup for the secure accessing of application.



&nbsp;	**Reference**: [Ingress Explanation](https://www.perplexity.ai/search/explain-the-k8s-ingress-with-a-xj245stzQ7KqNVc3b.slpw#2)



* Ingress file and Ingress controller are interdependent on each other. You have to install ingress controller such as AWS ALB ingress controller, Nginx, F5 on the instance in order to execute the ingress manifest.



**Note:**

	**->** ALB Controller is run on the cluster as a pod and is responsible to create ELB outside the cluster.

&nbsp;	-> To make this work you have to bind the service account of ALB controller to IAM role with policies. The binding is established with the help of     	   IAM OIDC Provider.

	

			**ALB Controller(with Service Account)--------> IAM OIDC Provider ---------> ELB(with IAM role policies)**



	**Reference:**[Ingress Controller](https://github.com/iam-veeramalla/ultimate-devops-project-aws/blob/main/14-kubernetes-ingress-controller.md)

 

	**->** ALB Controller pods can be installed within your specific cluster, and under a **namespace** using HELM chart



* Ingress file is written similarly to the deployment and service yaml manifests with the 'kind:ingress', 'ingressClassName:alb' (incase of ALB controller) \& set of rules for path and host based routing.

&nbsp;	**Note**: You cannot access the web application using ARN of load balancer incase of explicitly mentioned DNS in ingress file. As a work around you can 	      use a DNS proxy mapped to the IP address from nslookup command, edit the etc/hosts file in your local server and hit the DNS from browser. 



* Create a Route53 records in a public hosted zone, and route the alias to ALB. 
* Add the records to godaddy nameservers and update it.
* Edit the ingress file for a frontend internet facing application and replace the hostname with custom DNS name.



#### **CICD:**

* **CI** - Continuous Integration, **CD** - Continuous Delivery
* Whenever a Developer updates the code with new feature, bug fixes or enhancement and pushes the code to GitHub Repo, in order to check if the all the quality checks are good and is in working condition, a CI tool can be used to eliminate the manual intervention of end to end process. Tools like GitHub Actions or Jenkins play an important role in automating this predefined tasks in the structured order, thereby facilitating effective and efficient way to foster the SDLC process. 



**CI workflow(Jenkins/GitHub Actions):** GitHub Repo checkout ----> Unit tests ----> Static Code Analysis(SonarQube) ----> Build the code(Maven/ANT) ----> Create a docker image dynamically ----> Scan the docker image for security breach (Trivy) ----> Push the image to dockerhub registry ----> Create a dynamic k8s Manifest



**CD workflow(Jenkins/Argo CD/Flux):** K8s Manifests are used deploy the app to TEST/PROD servers ----> Configure for Observability and Monitoring(Prometheus, Grafana)



* But when working in an organization, as a DevOps Engineer you are responsible to configure the CICD for only selective microservices and not all.



###### **GitHub Actions:** 

* To begin with GitHub Action, DevOps engineer writes the .yaml files which contain all the build steps/instruction \& place that in a .github folder within GitHub branch. 

&nbsp;	**Note**: Using GitHub Action co-pilot within VS code is recommended as a peer 

* Each individual build jobs are run on a respective ubuntu server, followed by series of steps. 

&nbsp;	**Reference**: [ci.yaml](https://github.com/iam-veeramalla/ultimate-devops-project-demo/tree/main/.github/workflows) 

* Secrets in GitHub Actions are stored in GitHub Repo > Settings > Security > Secrets and Variables > Actions

&nbsp;	**Note**: Use Tokens instead of Passwords to login to tools like Docker, GitHub, SonarQube.

* To create a pre-requisite build before starting other build jobs, you need to use 'needs: \[<Build\_Name1>, <Build\_Name2> ]'  attribute.  





&nbsp;

