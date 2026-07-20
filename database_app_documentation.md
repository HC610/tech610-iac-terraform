# Terraform Explained Like You're 5

# What is Terraform?

Imagine you have a magic robot 🤖.

Instead of clicking lots of buttons in AWS, you simply write down what you want.

You tell the robot:

> "Please build me two computers, put security guards in front of them, give me a key to unlock them, and make them talk to each other."

The robot (Terraform) does all the hard work.

---

# Project Overview

This project builds:

```
                Internet
                    │
        ┌───────────┴───────────┐
        │                       │
     Port 80                 Port 3000
        │                       │
        └───────────┬───────────┘
                    │
             APP SERVER (EC2)
                    │
          Private Network Only
                    │
             DATABASE SERVER
                (MongoDB)
```

There are only **4 things** being created:

- 2 EC2 instances (computers)
- 2 Security Groups (security guards)

---

# variables.tf

Think of **variables.tf** as your **Settings page**.

Instead of writing values everywhere, you keep them in one place.

Like your phone settings.

Instead of changing the wallpaper 20 times...

You change it once.

Everything updates automatically.

---

# Variable

Example:

```hcl
variable "instance_type" {
  default = "t3.micro"
}
```

This creates a box.

```
┌─────────────────────┐
│ instance_type       │
├─────────────────────┤
│ t3.micro            │
└─────────────────────┘
```

Later...

Terraform opens the box.

```
var.instance_type

↓

t3.micro
```

That's all variables are.

Boxes with labels.

---

# What does var mean?

Whenever Terraform sees

```hcl
var.instance_type
```

it thinks

> "Go look inside the Variables box."

If it finds

```
instance_type

↓

t3.micro
```

Terraform replaces it.

So

```hcl
instance_type = var.instance_type
```

becomes

```hcl
instance_type = "t3.micro"
```

before AWS ever sees it.

---

# Provider

```hcl
provider "aws" {
  region = var.aws_region
}
```

Think of Terraform asking:

> Which cloud?

You answer

AWS.

Then Terraform asks

> Which country?

Variables say

```
eu-west-1
```

which is

Ireland 🇮🇪

Terraform now knows where to build everything.

---

# Security Groups

Security Groups are just...

# Security Guards 🚓

Imagine every computer has a security guard standing outside.

The security guard has a list.

Who is allowed inside?

Who is not?

That's literally what a Security Group does.

---

# App Security Group

Terraform creates a security guard.

```hcl
resource "aws_security_group" "web_ssh_sg"
```

The name

```
web_ssh_sg
```

is only Terraform's nickname.

AWS doesn't care.

Terraform uses it later.

---

# Ingress

Ingress means

# Coming IN

Imagine people knocking on your front door.

The guard asks

> Can you come inside?

Every ingress rule answers that question.

---

# SSH Rule

```hcl
from_port = 22
to_port   = 22
```

Open

Door 22

This is SSH.

SSH lets you remotely control your computer.

---

```hcl
cidr_blocks = [var.my_ip]
```

Suppose your IP is

```
90.192.47.140/32
```

The guard checks every visitor.

```
Visitor

↓

90.192.47.140

↓

YES

↓

Come in.
```

Everyone else gets

```
NO
```

Only your computer can SSH.

---

# Port 3000

```hcl
cidr_blocks = ["0.0.0.0/0"]
```

This means

Everyone.

Literally every computer on Earth.

Think

```
Everyone is invited.
```

---

# Port 80

Exactly the same.

Port 80 is where websites usually run.

Anyone can visit.

---

# Egress

Egress means

# Going OUT

Imagine people leaving your house.

Without egress...

Nobody can leave.

Your Ubuntu server couldn't

- install software
- update packages
- download files

So we allow everything out.

---

# EC2 Instance

```hcl
resource "aws_instance" "test_vm"
```

Terraform now builds a computer.

That's all an EC2 is.

A virtual computer.

---

# AMI

```hcl
ami = var.test_vm_ami_id
```

Think of an AMI as a cake recipe.

Instead of baking Ubuntu yourself...

AWS already has the recipe.

Terraform says

> Build my computer using THIS recipe.

---

# Instance Type

```hcl
instance_type = var.instance_type
```

Imagine buying a laptop.

Small

Medium

Large

You picked

```
t3.micro
```

which is

Small.

---

# SSH Key

```hcl
key_name = var.key_name
```

Imagine every house has a lock.

This is your key.

Only people with this key can unlock the house.

Without it...

You cannot SSH.

---

# Connecting the Security Guard

```hcl
vpc_security_group_ids = [
aws_security_group.web_ssh_sg.id
]
```

Earlier...

You hired a security guard.

Now you're saying

> Put THAT security guard outside THIS computer.

Terraform automatically finds the security group's ID.

You don't need to know it.

---

# User Data

This is one of Terraform's coolest features.

When AWS creates the computer...

Before giving it to you...

It asks

> Should I do anything first?

Your answer is

```hcl
user_data
```

Everything inside gets run automatically.

---

# The Script

```bash
#!/bin/bash
```

Means

Run these instructions using Bash.

---

```bash
export MONGODB_URI=...
```

Imagine giving your app the database's phone number.

You're saying

> If you need the database...

Call this address.

---

This part

```hcl
${aws_instance.db_vm.private_ip}
```

means

Terraform says

> Go find the database computer.

↓

Ask it for its private IP.

↓

Put the answer here.

Suppose the database gets

```
10.0.1.25
```

Terraform changes

```
${aws_instance.db_vm.private_ip}
```

into

```
10.0.1.25
```

automatically.

---

Then

```bash
cd /tech610-tic-tac-toe/app
```

means

Go into this folder.

---

Then

```bash
pm2 start index.js
```

means

Start my Node.js application.

The app starts automatically.

You don't have to SSH in and do it yourself.

---

# Database Server

Terraform now builds

Another computer.

Exactly like the App Server.

Different AMI.

Different Security Group.

---

# Database Security Group

This security guard is much stricter.

Only two people may enter.

---

# Rule 1

SSH

Only you.

---

# Rule 2

MongoDB

```hcl
security_groups = [
aws_security_group.web_ssh_sg.id
]
```

This is the most important line in the project.

Notice...

It DOES NOT say

```hcl
cidr_blocks
```

Instead...

It says

> I don't care about IP addresses.

I only care WHICH SECURITY GROUP the request comes from.

Imagine a nightclub.

The database security guard asks

> Do you have the blue wristband?

The blue wristband is

```
web_ssh_sg
```

App Server

✅ Has blue wristband

Come in.

Random EC2

❌ No wristband

Go away.

This makes the database private.

Only the App Server can talk to it.

---

# Tags

Every resource has

```hcl
tags
```

Think of putting your name on your school books.

Instead of

```
i-04b123456
```

AWS shows

```
tech610-hassan-tf-db-tttapp-first-vm
```

Much easier to recognise.

---

# How Terraform Reads Everything

Terraform works like this.

## Step 1

Read variables.

```
instance_type

↓

t3.micro
```

Remember it.

---

## Step 2

Read resources.

Whenever Terraform sees

```
var.instance_type
```

replace it with

```
t3.micro
```

---

## Step 3

Build resources in the correct order.

First

Security Groups

↓

Database

↓

App Server

Terraform knows the App Server needs the database IP.

So it waits until the database exists.

---

# Resource References

Whenever you see something like

```hcl
aws_security_group.web_ssh_sg.id
```

Read it like English.

> Find the Security Group called web_ssh_sg.

↓

Get its ID.

↓

Use it here.

---

Whenever you see

```hcl
aws_instance.db_vm.private_ip
```

Read it like English.

> Find the database computer.

↓

Get its private IP.

↓

Use it here.

Terraform does this automatically.

---

# Everything In One Story

Terraform says:

> Go to AWS in Ireland.

↓

Build two computers.

↓

One is my App.

↓

One is my Database.

↓

Give me the SSH key so I can log in.

↓

Put a security guard in front of each one.

↓

Only I can SSH.

↓

Everyone can visit my website.

↓

Nobody on the internet can reach the database.

↓

Only the App Server may talk to the Database.

↓

When the App Server starts...

Automatically start my Node application.

↓

Label everything so I can easily find it inside AWS.

---

# The 3 Things You Need To Remember

## 1. Variables

Variables are just labelled boxes.

```
instance_type

↓

t3.micro
```

Terraform opens the box whenever it sees

```
var.instance_type
```

---

## 2. Resources

Resources create things.

Examples

```
resource "aws_instance"
```

Creates a computer.

```
resource "aws_security_group"
```

Creates a security guard.

---

## 3. References

References connect resources together.

Example

```
aws_instance.db_vm.private_ip
```

means

> Find the database.

↓

Get its IP.

↓

Use it here.

Terraform figures out the correct order automatically.

---

# One Sentence To Remember Forever

**Terraform is a robot that reads your settings (variables), builds your AWS resources (resources), and connects them together (references) so you don't have to do it manually.**
