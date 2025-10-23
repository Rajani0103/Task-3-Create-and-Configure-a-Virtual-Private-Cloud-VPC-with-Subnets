# 🧩 Task 3: Create and Configure a Virtual Private Cloud (VPC) with Subnets

## 🎯 Objective
To understand cloud networking by creating a Virtual Private Cloud (VPC)with public and private subnets, enabling controlled internet access.  
This demonstrates secure cloud architecture and isolation of resources.

## 🛠️ Tools Used
- **AWS Free Tier**
  - VPC
  - Subnets
  - Route Tables
  - Internet Gateway
  - Security Groups

## ⚙️ Steps Performed

### 1️⃣ Login to AWS Console
- Logged into **AWS Management Console**
- Opened **VPC Dashboard**

### 2️⃣ Create a Virtual Private Cloud (VPC)
- **VPC Name:** `task-3`
- **IPv4 CIDR Block:** `10.0.0.0/16`
- **Region:** `ap-south-1 (Mumbai)`

### 3️⃣ Create Subnets
#### Public Subnet:
- **Name:** `public-subnet-1`
- **CIDR:** `10.0.1.0/24`
- **Auto-assign Public IP:** Enabled 

#### Private Subnet:
- **Name:** `private-subnet-1`
- **CIDR:** `10.0.2.0/24`
- **Auto-assign Public IP:** Disabled  

### 4️⃣ Internet Gateway (IGW)
- Created **Internet Gateway**
- Attached to the VPC (`task-3`)

### 5️⃣ Route Table Configuration
#### Public Route Table:
- Added Route → `0.0.0.0/0` → Internet Gateway  
- Associated with **Public Subnet**

#### Private Route Table:
- Default route only (no internet access)  
- Associated with **Private Subnet**

### 6️⃣ Verification
- Public Subnet → Internet Accessible 
- Private Subnet → Isolated 


## 🧭 Configuration Summary

| Resource | Name | CIDR Block | Internet Access | Remarks |
|-----------|------|-------------|------------------|----------|
| **VPC** | task-3 | 10.0.0.0/16 | N/A | Main VPC |
| **Subnet 1** | public-subnet-1 | 10.0.1.0/24 | Yes | Public |
| **Subnet 2** | private-subnet-1 | 10.0.2.0/24 | No | Private |


## 💡 Outcome
By completing this task:
- Understood **VPC network segmentation**
- Learned how **public** and **private** subnets function
- Configured **Internet Gateway** and **Route Tables**
- Achieved secure and organized **cloud networking setup**


