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


