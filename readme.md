
---
## 📘 Overview

Terraform stores information about your infrastructure in a **state file**.  
The `terraform state` command group allows you to:

- Inspect resources Terraform manages  
- Move or rename resources inside the state  
- Remove resources from state without deleting them  
- Pull/push state files  
- Update provider references  
- Import existing resources into Terraform  

This guide lists the most commonly used state commands with clear examples.

---

## 🟦 1. `terraform state list`

### **Purpose**  
List all resources currently tracked in the Terraform state.

### **Example**

```sh
terraform state list
```

### **Example Output**

```
aws_vpc.main
aws_subnet.private
aws_security_group.main
aws_instance.myserver
```

---

## 🟦 2. `terraform state show`

### **Purpose**  
Display detailed attributes of a resource stored in the state.

### **Example**

```sh
terraform state show aws_instance.myserver
```

This prints all known attributes, including IDs, IPs, tags, and metadata.

---

## 🟦 3. `terraform state mv`

### **Purpose**  
Move or rename a resource inside the state file.  
Useful when reorganizing modules or renaming resources **without recreating them**.

### **Rename a resource**

```sh
terraform state mv aws_instance.myserver aws_instance.webserver
```

### **Move a resource into a module**

```sh
terraform state mv aws_vpc.main module.network.aws_vpc.main
```

---

## 🟦 4. `terraform state rm`

### **Purpose**  
Remove a resource from state **without destroying it** in AWS.

Useful when:

- You want Terraform to forget a resource  
- You imported something incorrectly  
- You want to recreate a resource cleanly  

### **Example**

```sh
terraform state rm aws_security_group.main
```

---

## 🟦 5. `terraform state pull`

### **Purpose**  
Download the current state file (especially useful with remote backends).

### **Example**

```sh
terraform state pull > state-backup.json
```

---

## 🟦 6. `terraform state push`

### **Purpose**  
Upload a modified state file back to the backend.

### **Example**

```sh
terraform state push state-backup.json
```

---

## 🟦 7. `terraform state replace-provider`

### **Purpose**  
Update provider references inside the state file.  
Useful when migrating from legacy providers or changing namespaces.

### **Example**

```sh
terraform state replace-provider \
  registry.terraform.io/-/aws \
  registry.terraform.io/hashicorp/aws
```

---

## 🟦 8. `terraform import`  
*(Not technically under `state`, but directly related)*

### **Purpose**  
Import an existing AWS resource into Terraform state.

### **Example**

```sh
terraform import aws_vpc.main vpc-1234567890
```

---

## 🟦 Full Command Summary

| Command | Purpose |
|--------|---------|
| `terraform state list` | List all resources in state |
| `terraform state show` | Show attributes of a resource |
| `terraform state mv` | Move/rename resources in state |
| `terraform state rm` | Remove resource from state |
| `terraform state pull` | Download state file |
| `terraform state push` | Upload state file |
| `terraform state replace-provider` | Update provider references |
| `terraform import` | Add existing resources to state |

---

## 🧠 Best Practices

### ✔️ Use state commands when:
- Fixing drift between Terraform and AWS  
- Renaming resources without recreation  
- Moving resources into modules  
- Cleaning up incorrect imports  
- Migrating providers  

### ❌ Avoid state commands when:
- You can fix the issue by updating Terraform code  
- You are unsure of the impact  
- You are working in a team without coordination  

State commands are powerful — use them carefully.

---

## 📦 Summary

Terraform state commands help you:

- Inspect (`list`, `show`)  
- Modify (`mv`, `rm`, `replace-provider`)  
- Sync (`pull`, `push`)  
- Import (`import`)  

Understanding these commands gives you full control over Terraform-managed infrastructure and helps you maintain clean, predictable deployments.

---


