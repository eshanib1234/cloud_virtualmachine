# cloud_virtualmachine
2. Creating Compute Engine Virtual Machine Launch a Compute Engine virtual machine without an external IP address and enable Private Google Access on the subnet for secure service connectivity.
Activity 3: Essential Google Cloud Infrastructure: Foundation
Lab: Creating Virtual Machines &amp; Working with Virtual Machines

Step 1: Go to VPC Network
* Google Cloud Console
* Navigate: Navigation Menu → VPC Network → VPC networks

Step 2: Create Custom VPC
* Click Create VPC Network
* Fill:
        Name: custom-vpc
        Subnet mode: ✅ Custom
        Click Create

Step 3: Create Subnet with Private Google Access
*Open your VPC → click Add subnet
*Enter:
        Name: subnet-private
        Region: us-central1
        IP range: 10.0.3.0/24
🔑 Enable:
✅ Private Google Access
Click Create

Step 5: Create VM WITHOUT External IP

Go to:

Compute Engine → VM instances → Create Instance
Fill:
Name: vm-private
Region: us-central1
Zone: us-central1-a
Machine type: e2-micro (or default)

🚫 Remove External IP

Scroll to Networking section:

Click Networking
Under Network interfaces:
Select your subnet: subnet-private
Find External IPv4 address
Change it to: ❌ None
Click Create
