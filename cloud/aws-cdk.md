# **AWS CDK (Cloud Development Kit)**

AWS Cloud Development Kit (AWS CDK) is an open-source Infrastructure as Code (IaC) framework that allows developers to define and provision AWS infrastructure using general-purpose programming languages.

Basically you write the code and using that code you can create EC2 instances with configured settings, S3 buckets or any other AWS infrastructure. Fundamentally, developers can define infrastructure programmatically and manage it through version control.

It supports TypeScript, JavaScript, Python, Java, C# and Go.

## **Infrastructure as Code**

Infrastructure as Code is the practice of defining, provisioning and managing infrastructure through code rather than manual processes.

Infrastructure includes but not limited to:

* Virtual Machines (EC2 instances)  
* Databases (RDS)  
* Storage Buckets (S3)  
* Virtual Networks (VPC)


### **How AWS CDK works**

AWS CDK only provides the interface to write infrastructure as code to create AWS infrastructure, resources and services.  
It only creates the template which the AWS service AWS CloudFormation uses as a template to create those resources.

AWS CloudFormation is also an IaaS as it uses JSON and YAML file to define & manage AWS resources however CDK allows you to do that via general purpose programming languages.  

```mermaid
flowchart TD
    A["<b>AWS CDK</b><br/>Define infrastructure using programming languages"]
    B["<b>CloudFormation Template (JSON/YAML)</b><br/>Declarative infrastructure definition"]
    C["<b>AWS CloudFormation Service</b><br/>Executes the required AWS resource operations"]
    D["<b>Actual AWS Infrastructure</b><br/>Resources created, updated or deleted"]

    A -->|Synthesis| B
    B -->|Deployment| C
    C --> D

```

## **Core CDK Concepts**

### **App**

The **App** is the root/container of your entire CDK program.

Your app can contain one or more stacks.

It is the whole CDK application.

### **Stack**

A stack is a single unit of deployable collection of AWS resources. You deploy a stack. Stack is what CDK converts into a CloudFormation template which creates a Cloudformation Stack managing the resources defined in the stack.

### **Resource**

A **resource** is an actual piece of AWS infrastructure you want to exist like an EC2 instance, storage bucket (S3). 

Resources are what is created in a stack.

### **Construct**

A **Construct** is an abstract term and is a basic building block for representing infrastructure (resources) in code.

In code it would look as following,

```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';

// 1. APP
const app = new cdk.App();
// 2. STACK
const stack = new cdk.Stack(app, 'MyStack');


// 3. CONSTRUCT
const bucket = new s3.Bucket(stack, 'MyBucket'); // defines & represent the s3 bucket (a resource)
```

## Getting Started

We will learn about `aws-cdk` by implementing CI/CD of Jenkins in [recruitely](https://github.com/ch-arslanahmad/recruitly). This may or may not be a general doc to learn aws-cdk.


Install node & npm. Then install `aws-cdk` via `npm` (the easiest out of box way to install the CLI),

```sh
npm install -g aws-cdk # install AWS CDK 
cdk --version
cdk --help
cdk init --list # list all templates of the cdk
```
To initialize the app following `sample-app` template.

```sh
cdk init sample-app --language typescript
```
<img width="891" height="737" alt="image" src="https://github.com/user-attachments/assets/72365036-fab2-4c16-98e7-f339cb726a90" />


It initializes the project in the current directory instead of creating a new like `npm`.

You would have the following structure:  

<img width="498" height="308" alt="image" src="https://github.com/user-attachments/assets/854f0cd6-1dfc-4528-8b1f-7b858902d03f" />

* `bin/`, starts the CDK App, basically project entry point  
* `lib/`, defines the infrastructure, like i have `jenkins-stack.ts` file, which will tell all the resources and infrastructure does this stack handle  
* `tests/`, testing of the infrastructure  
* `cdk.json`, tells how to run the application

Other files are basic typescript artifacts.

We may use the following command to convert the code into a Cloudformation template.

```sh
cdk synth # synthesize
```

> [!important]  
> It generates the CloudFormation representation of your infrastructure. It doesn't deploy those resources.  

### Configuring AWS Authentication

Install AWS CLI

```bash
mise use -g aws-cli@latest # omarchy
sudo pacman -S aws-cli-v2 # arch
```

For different OS and better guide see the [official site](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

Then login via `aws-cli`

```bash
aws login
aws login --remote # sometimes this works better however manual ( copy link, and paste code )
```

<img width="782" height="373" alt="image" src="https://github.com/user-attachments/assets/841aaac6-3aa0-4146-97f3-265647575d51" />

### Configure VPC

For a stack, it must have a VPC, even if you use a default VPC, you must define it in the file.

For example,

```ts
import { Duration, Stack, StackProps } from "aws-cdk-lib/core";
import { Construct } from "constructs";
import * as ec2 from "aws-cdk-lib/aws-ec2";

export class JenkinsStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // using default VPC for Jenkins stack, you can also create a new VPC if needed
    const vpc = ec2.Vpc.fromLookup(this, "DefaultVpc", {
      isDefault: true,
    });
  }
}
```

You may even define your own custom VPC,

```ts
const vpc = new ec2.Vpc(this, 'RecruitlyVpc', {
  maxAzs: 1,
  natGateways: 0,
  subnetConfiguration: [
    {
      name: 'Public',
      subnetType: ec2.SubnetType.PUBLIC,
      cidrMask: 24,
    },
  ],
});
```

### Setup Security Groups

You must setup security groups for the instances.

AWS **security groups** are virtual firewalls that control *inbound* (data/request you recieve) and *outbound* (data/request you send) network traffic for associated resources (like EC2 instances) at the instance/network-interface level.

They are **stateful** (inbound connection from a port is allowed, the response is automatically allowed back out & vice versa), **allow-only** (no explicit deny rules), and cost nothing extra.

I added the following security groups in the `JenkinsStack` class constructor method.

```ts

  // === Security Groups ===

    const jenkinsSg = new ec2.SecurityGroup(this, "JenkinsSecurityGroup", {
      vpc,
      description: "Security group for Jenkins",
      allowAllOutbound: true,
    });

    // port 22 and 8080 allowed to access from outside (jenkins)
    jenkinsSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(22), "SSH"); // formal word for inbound is ingress
    jenkinsSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(8080), "Jenkins"); // inbound rule

    const sonarSg = new ec2.SecurityGroup(this, "SonarQubeSecurityGroup", {
      vpc,
      description: "Security group for SonarQube",
      allowAllOutbound: true,
    });

    // port 22 and 9000 allowed to access from outside (sonarqube)
    sonarSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(22), "SSH");
    sonarSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(9000), "SonarQube");

    const dockerSg = new ec2.SecurityGroup(this, "DockerSecurityGroup", {
      vpc,
      description: "Security group for Docker deployment host",
      allowAllOutbound: true,
    });

    // port 22 and 9000 allowed to access from outside (docker)
    dockerSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(22), "SSH");
    dockerSg.addIngressRule(ec2.Peer.anyIpv4(), ec2.Port.tcp(80), "HTTP");

```

After adding this verify if the added security groups code is correct, run the following,

```bash
npm run build
cdk synth
```
> [!important]
> Make sure you are in the folder when running this.



<img width="907" height="1011" alt="image" src="https://github.com/user-attachments/assets/930c96a3-499b-419a-848d-73e8051273a5" />

### Setup SSH Keypair

Now we need SSH pair key to link with EC2 instances so we can use that pair to SSH into any of the instances.

You may create it from AWS website,

<img width="1869" height="868" alt="image" src="https://github.com/user-attachments/assets/7e3b9118-e702-4f10-b536-4d4db9a9fadd" />

Get the SSH key via CLI,
```shell
aws ec2 create-key-pair \
  --region us-east-1 \
  --key-name recruitly-key \
  --query 'KeyMaterial' \
  --output text > ~/.ssh/recruitly-key.pem

chmod 400 ~/.ssh/recruitly-key.pem # not needed if using Windows
```

And there may be other ways but these are 2 most common. You may also create SSH pairs via code however they are not saved to disk and you may need to install them later on.

Now in our case, CDK should reference the existing SSH pair; it should not create a new pair or handle your private key. The private key stays on your machine.

We add the following to the constructor,

```ts
const keyPair = ec2.KeyPair.fromKeyPairName(
  this,
  "DevopsKeyPair",
  "devops-key",
);
```

### Select ISO

An AMI is the machine image EC2 uses to create an instance. We want  Ubuntu 24.04 (Cannonical) image, and we’ll use the same selection for all three servers.
Add this inside the constructor, after the key-pair reference:

```ts
const ubuntu2404 = ec2.MachineImage.lookup({
  name: "ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*",
  owners: ["099720109477"],
});
```

The owner ID restricts the lookup to Canonical, no third-party ISOs.

### Setup Instaces 

Now setup an instance with:
- VPC, VPC subnets
- image
- security group
- SSH key pair
- 

```ts
    const publicSubnets = { subnetType: ec2.SubnetType.PUBLIC }; // create a public subnet for the instances

    const jenkins = new ec2.Instance(this, "JenkinsInstance", {
      vpc,
      vpcSubnets: publicSubnets,
      instanceType: new ec2.InstanceType("t3.micro"),
      machineImage: ubuntu2404,
      securityGroup: jenkinsSg,
      keyPair,
      associatePublicIpAddress: true, // public IP to be assigned to this instance
      blockDevices: [
        {
          deviceName: "/dev/sda1",
          volume: ec2.BlockDeviceVolume.ebs(8, {
            volumeType: ec2.EbsDeviceVolumeType.GP3,
            encrypted: true,
          }),
        },
      ],
    });
// we then create docker + sonarcube instance
```

You may add the following to get the public IP of the instances created,

```ts
    new CfnOutput(this, "JenkinsPublicIp", {
      value: jenkins.instancePublicIp,
    });
```

[View Jenkins Stack Implementation (Lines 85–140)](https://github.com/ch-arslanahmad/recruitly/blob/jenkins-ci/cd/infra/jenkins/lib/jenkins-stack.ts#L85-L140)


