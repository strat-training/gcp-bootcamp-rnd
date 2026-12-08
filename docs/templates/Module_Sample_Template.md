# Module 1: The Terraform Cheat Sheet & IaC Foundations

Core ideas, the moving parts, the four commands you will use every day, and the habits worth building from day one.

> **Welcome to the bootcamp!**
> This is your starting point. Read it top to bottom in your first days to get the big picture. After that, keep it handy: jump to the **Terraform Workflow** (section 4), the **Command Cheat Sheet** (section 5) or the **Glossary** (last page) whenever you need a quick refresher. You don't need to memorize anything yet. You will use all of this again and again in the labs.

## What you'll cover

| # | Section | What you'll learn |
|---|---------|-------------------|
| 1 | IaC Overview | Infrastructure as Code versus manual AWS console clicking |
| 2 | Intro to Terraform | What Terraform is, how it works, and why teams use it |
| 3 | The Big Picture | How Providers, Resources, State, and Modules fit together |
| 4 | The Terraform Workflow | The write, init, plan, apply loop, with a diagram |
| 5 | Command Cheat Sheet | Quick reference for the core commands and handy helpers |
| 6 | Quick lab: your first local Terraform run | A local-only `local_file` lab with no cloud credentials |
| 7 | Day-One Best Practices | terraform fmt, no hardcoded credentials, always review the plan |
| | End-of-module quiz | Multiple-choice check of the module's core ideas |
| | Glossary | One-line definitions of the terms in this module |

---

## 1. IaC Overview

**Infrastructure as Code (IaC)** means describing your infrastructure (servers, networks, databases, permissions) in text files that a tool reads and turns into real resources. Instead of clicking through the AWS console, you write what you want, and the tool makes it so.

### Manual console clicking vs. IaC

| | Manual (AWS console) | Infrastructure as Code |
|---|---|---|
| Repeatability | Hard to reproduce exactly; depends on memory and screenshots | Same code gives the same result every time |
| Speed at scale | Slow; each environment is built by hand | Spin up or tear down whole environments in minutes |
| Change history | Little or none; who changed what? | Stored in version control with full history |
| Review | Changes happen immediately | Changes can be peer-reviewed before they happen |
| Drift | Easy for environments to quietly diverge | Code is the source of truth; drift is detectable |
| Documentation | Separate, often outdated | The code is the documentation |

---

## 2. Intro to Terraform

**Terraform** is an IaC tool from HashiCorp. You write configuration files describing the infrastructure you want, and Terraform talks to your cloud (AWS in this bootcamp) to create, update, or delete resources so reality matches your files.

### Three ideas to hold on to

- **Declarative.** You describe the *end state* ("I want one S3 bucket with these settings"), not the step-by-step instructions. Terraform works out what to create, change, or delete to get there.
- **Plan before you act.** Terraform can show you exactly what it is about to do before it does anything. This is what makes changes safe and reviewable.
- **Cloud-agnostic.** The same tool and workflow work across AWS, Azure, Google Cloud, Kubernetes, GitHub, and many other platforms through plugins called providers.

### What you write: HCL

Terraform files end in `.tf` and are written in **HCL** (HashiCorp Configuration Language), a readable format built for describing infrastructure. If you can read a recipe, you can read HCL:

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-team-logs-bucket"
}
```

### Why teams choose Terraform

- One consistent workflow for every cloud and service.
- Code lives in Git, so every change is tracked, reviewed, and reversible.
- Environments (dev, test, prod) can be built from the same code, so they match.
- A large community and library of ready-made providers and modules.

---

## 3. The Big Picture

Four concepts explain most of how Terraform works.

| Concept | What it is | Think of it as |
|---------|------------|----------------|
| **Provider** | A plugin that lets Terraform talk to a platform's API (AWS, Azure, GitHub, and many more). | The translator between your code and the cloud |
| **Resource** | A single piece of infrastructure you declare, such as an S3 bucket or EC2 instance. | One item on your shopping list |
| **State** | A record of what Terraform has created and the real-world IDs behind it (terraform.tfstate). | Terraform's memory |
| **Module** | A reusable bundle of Terraform configuration. Every config is a module; you can also call others. | A function you can call again and again |

### A minimal example

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "demo" {
  bucket = "my-unique-demo-bucket-12345"
}
```

- The **provider** block configures how Terraform connects to AWS.
- The **resource** block declares one bucket. `aws_s3_bucket` is the type; `demo` is your local name for it.
- After an apply, the bucket's details are written to **state**, so Terraform knows it exists next time.

> **Why state matters**
> Terraform plans by comparing your code, the state file, and the real infrastructure. Lose or corrupt the state and Terraform loses track of what it manages. Treat it as important, and never edit it by hand.

---

## 4. The Terraform Workflow

Everything you do in Terraform follows the same loop: **write** your code, **initialize** the project, **plan** to preview, then **apply** to make it real. Destroy is the optional last step when you want to clean up.

```mermaid
flowchart LR
    W["<b>1. Write</b><br/><code>main.tf</code><br/>Describe what you want<br/>in .tf files"]
    I["<b>2. Init</b><br/><code>terraform init</code><br/>Download the providers<br/>and set up the folder"]
    P["<b>3. Plan</b><br/><code>terraform plan</code><br/>Preview the changes.<br/>Nothing is touched yet"]
    A["<b>4. Apply</b><br/><code>terraform apply</code><br/>Build the changes in AWS<br/>and save them to state"]
    D["<b>5. Destroy</b><br/><code>terraform destroy</code><br/>Tear it all down when you're done<br/>(labs, cleanup)"]
    R(["Read the plan first!"])

    W --> I --> P --> A
    A -.-> D
    R -.- P
    A -- "Need a change? Edit the code, then plan and apply again." --> W

    style W fill:#F3F2FD,stroke:#5C4EE5,stroke-width:2px,color:#1F2330
    style I fill:#F3F2FD,stroke:#5C4EE5,stroke-width:2px,color:#1F2330
    style P fill:#F3F2FD,stroke:#5C4EE5,stroke-width:2px,color:#1F2330
    style A fill:#F3F2FD,stroke:#5C4EE5,stroke-width:2px,color:#1F2330
    style D fill:#FFFFFF,stroke:#5A6072,stroke-width:2px,stroke-dasharray: 5 4,color:#1F2330
    style R fill:#FEF3C7,stroke:#B45309,color:#B45309
```

*Solid arrows are the normal path. The dashed step (destroy) is optional.*

### What happens at each step

| Step | In plain words | What you check |
|------|----------------|----------------|
| **1. Write** | Create or edit `.tf` files that describe the infrastructure you want. | Does the code say what you actually intend? |
| **2. Init** | Terraform downloads the providers (and modules) your code needs. Run it once per project, and again after adding a new provider or module. | It finishes with a success message. |
| **3. Plan** | Terraform compares your code to the state and the real infrastructure, then lists what it *would* do. Nothing changes yet. | Read every line. Anything being destroyed or replaced that you didn't expect? |
| **4. Apply** | Terraform carries out the plan, then records the result in state. It asks you to type `yes` first. | The summary shows the counts you expected. |
| **5. Destroy** | Removes everything this configuration created. Use it to clean up labs so you aren't billed for idle resources. | You are in the right project and workspace. |

> **The loop never really ends**
> Infrastructure changes over time. To change something, edit the code, run **plan** to see the effect, then **apply**. You rarely start from scratch: you adjust and repeat.

---

## 5. Command Cheat Sheet

The core workflow is four commands, usually run in this order.

| Command | What it does | When to use it |
|---------|--------------|----------------|
| `terraform init` | Downloads providers and modules, and sets up the working directory and backend. | First time in a project, or after adding a provider/module |
| `terraform plan` | Shows what Terraform *would* create, change, or destroy. Makes no changes. | Before every apply |
| `terraform apply` | Executes the plan and updates state. Asks for confirmation by default. | When the plan looks right |
| `terraform destroy` | Removes everything the configuration manages. | Tearing down labs and temporary environments |

### Typical session

```bash
terraform init       # prepare the directory
terraform fmt        # tidy the formatting
terraform validate   # catch syntax errors
terraform plan       # preview the changes
terraform apply      # make the changes (type "yes" to confirm)
terraform destroy    # clean up when finished
```

### Handy helpers

| Command | What it does |
|---------|--------------|
| `terraform fmt` | Reformats your files to the standard style |
| `terraform validate` | Checks the configuration for syntax and consistency errors (no cloud calls) |
| `terraform show` | Displays the current state, or a saved plan, in readable form |
| `terraform output` | Prints the output values defined in your configuration |
| `terraform state list` | Lists the resources Terraform is currently tracking |
| `terraform -help` | Lists all commands; add a command name for details on it |

### Reading a plan

| Symbol | Meaning |
|--------|---------|
| `+` | Resource will be created |
| `~` | Resource will be updated in place |
| `-` | Resource will be destroyed |
| `-/+` | Resource will be destroyed and recreated (replaced) |

---

## 6. Quick lab: your first local Terraform run

This is the one hands-on lab for Module 1. It is **local only**: Terraform manages a text file on your machine, not an AWS resource. No AWS account, profile or credentials are needed.

> **What you'll build**
> One root module in `intro/` that creates `hello.txt`, updates it in place, then destroys it. The goal is to see the full `init → fmt → validate → plan → apply → destroy` cycle before you touch the cloud.

### 6.1 Set up the project

Create a folder and move into it. All work for this lab stays inside `intro/`.

```bash
mkdir -p terraform-bootcamp/intro
cd terraform-bootcamp/intro
terraform version
```

### 6.2 Write the configuration

Create `main.tf` with the local provider and one `local_file` resource:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform\n"
}
```

| Part | What it means |
|------|---------------|
| `terraform.required_providers` | Tells Terraform to download the `hashicorp/local` provider |
| `resource "local_file" "hello"` | Declares one managed local file with the local name `hello` |
| `filename` | Where the file is written on disk |
| `content` | The text Terraform will put in the file |

### 6.3 Run the workflow

Run the commands in order and read the output before moving on.

```bash
terraform init      # downloads the local provider into .terraform/
terraform fmt       # rewrites main.tf in canonical style
terraform validate  # checks syntax and internal consistency
terraform plan      # previews: 1 to add, 0 to change, 0 to destroy
terraform apply     # type "yes" to create hello.txt
```

After apply, confirm the file exists:

```bash
cat hello.txt
```

Expected result:

```text
Hello from Terraform
```

### 6.4 Update in place

Change the `content` value in `main.tf`, for example:

```hcl
content = "Hello from Terraform - updated\n"
```

Then run:

```bash
terraform plan
terraform apply
```

The plan should show **1 to change** with the `~` symbol — an in-place update, not a destroy and recreate. Apply it and confirm the file contents changed.

### 6.5 Inspect state, then destroy

Terraform records what it manages in `terraform.tfstate`. Take a look, but **never edit or commit it**:

```bash
terraform state list
terraform show
```

When you're done, clean up:

```bash
terraform plan -destroy
terraform destroy
```

Type `yes` only after reading the destroy plan. Confirm `hello.txt` is gone.

> **Lab checklist**
> ☐ `terraform init` completed successfully 
 ☐ `fmt` and `validate` pass 
☐ Plan reviewed before every apply 
☐ `hello.txt` created, updated and destroyed 
☐ `terraform.tfstate` observed, not committed 
☐ `.terraform/` and `*.tfstate*` added to `.gitignore`

---

## 7. Day-One Best Practices

### Format your code with terraform fmt

`terraform fmt` rewrites your files into the canonical style: consistent indentation, alignment, and spacing. Run it before every commit so diffs stay small and code reviews stay focused on substance.

### Never hardcode credentials

Access keys and secrets in `.tf` files end up in version control and in state, where they can leak. Authenticate another way:

- Use **environment variables** (for example `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`) or a named **AWS CLI profile**.
- Prefer **IAM roles** or short-lived credentials (such as SSO) where possible.
- Add `*.tfstate`, any `*.tfvars` holding secrets, and `.terraform/` to `.gitignore`.

```hcl
# Bad: secrets in code
provider "aws" {
  access_key = "AKIA...."      # never do this
  secret_key = "wJalr...."
}

# Good: let the provider read credentials from the environment
provider "aws" {
  region = "ap-southeast-1"
}
```

### Always review the plan before applying

The plan is your safety net. Read it every time, and look especially for unexpected **destroy** or **replace** lines. For teams and automation, save the plan and apply exactly that file:

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

> **Day-one checklist**
☐ Run `terraform fmt` before committing
☐ No secrets in code or in Git
☐ Read the plan, every time
☐ Destroy lab resources when you're done to avoid surprise AWS bills

---

## End-of-module quiz

Choose the best answer for each question. The correct answer and a short explanation are hidden directly after each question.

### Question 1

What is the main difference between Infrastructure as Code and clicking through the AWS console?

- A) IaC only works with AWS, while the console works with any provider
- B) IaC describes the desired result in version-controlled files; console changes are manual and hard to reproduce
- C) IaC requires no plan before changes are made
- D) The console is faster and more repeatable at scale

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

IaC stores the desired state as code, so it can be reviewed, versioned and repeated. Manual console clicking depends on memory and screenshots, is slow at scale and lets environments drift apart.

</details>

### Question 2

Which block in Terraform declares which plugins the configuration needs?

- A) `resource`
- B) `output`
- C) `required_providers` inside a `terraform` block
- D) `variable`

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

The `terraform` block declares requirements such as the CLI version and `required_providers`, which lists provider sources and version constraints. `resource`, `variable` and `output` blocks serve different purposes.

</details>

### Question 3

What does the local `local_file` resource in the Module 1 lab manage?

- A) An AWS S3 bucket
- B) A text file on the local filesystem
- C) A Terraform Cloud workspace
- D) A provider plugin

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

The `hashicorp/local` provider manages a `local_file` resource — here a small text file on disk. It lets you learn the Terraform workflow without needing cloud credentials.

</details>

### Question 4

What does `terraform plan` do?

- A) Applies changes immediately
- B) Deletes all managed resources
- C) Previews the changes Terraform would make without changing anything
- D) Installs provider plugins

<details>
<summary><strong>Show answer</strong></summary>

**Answer: C**

A plan compares configuration, state and the real environment, and shows creates, updates and destroys. It makes no changes — that is what `apply` and `destroy` are for.

</details>

### Question 5

Why must access keys never be written into `.tf` files?

- A) Terraform cannot read them from configuration
- B) Configuration is committed to Git and values can end up in state, so keys would leak
- C) Keys make `terraform fmt` fail
- D) Providers require keys to be set in the environment only

<details>
<summary><strong>Show answer</strong></summary>

**Answer: B**

`.tf` files are version-controlled, and configuration values can be recorded in state. Static keys in either place are a leak risk. Use a profile, role or short-lived session outside the files instead.

</details>

---

## Glossary

| Term | Meaning |
|------|---------|
| **Infrastructure as Code (IaC)** | Managing infrastructure by writing it as code instead of clicking in a console |
| **Terraform** | The IaC tool you'll use in this bootcamp, made by HashiCorp |
| **HCL** | HashiCorp Configuration Language, the readable syntax used in `.tf` files |
| **Configuration** | The set of `.tf` files in a folder that describe your infrastructure |
| **Declarative** | Describing the end result you want, not the steps to get there |
| **Provider** | A plugin that connects Terraform to a platform such as AWS |
| **Resource** | One piece of infrastructure you declare, such as a bucket or a server |
| **State** | Terraform's record of the resources it created and manages |
| **Backend** | Where state is stored: local disk by default, or a shared remote location for teams |
| **Module** | A reusable package of Terraform configuration |
| **Plan** | A preview of the changes Terraform would make |
| **Apply** | Carrying out the planned changes |
| **Drift** | When real infrastructure no longer matches your code, usually after manual changes |
