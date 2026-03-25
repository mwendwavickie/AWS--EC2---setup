# Create an AWS EC2 instance.

## Sign up for an Amazon AWS account
1. Navigate to the EC2 Dashboard.
   
2. Choose EC2 from the Compute section.
   
##  Launch a new instamce.
1. Click launch a new instance.

2. On the "Launch an Instance" page, enter a name for your instance (e.g., my-first-ec2-server).

3. Now configure your server settings.
   
## Choose Amazon Machine Image
1. Select an Amazon Machine Image (AMI), which is the OS for your server.

2. For beginners, choose Amazon Linux 2, Ubuntu, or Windows, depending on your needs.

3. AMIs come preconfigured with OS and some software like templates.
   
## Select Instance Type
1. Select the instance type (defines CPU and memory).

2. For Free Tier, choose t2.micro — 1 vCPU and 1 GB RAM.

3. Avoid selecting higher types like t2.small, t3.medium, etc., unless needed, as they may incur charges.
    
## Configure Key Pair
1. EC2 instances use SSH key pairs for secure access.

2.Click Create new key pair:

3. Enter a name.

4. Choose file format: .pem for Linux/macOS or .ppk for Windows (for PuTTY).

5. Download the key file and save it securely (you won’t be able to download it again).

6.  Select the created key pair from the dropdown.

## Network and Storage Configuration
1. Network Settings: Use the default VPC and subnet unless you have specific networking needs.

2. Firewall (Security Group): Allow SSH (port 22) for Linux or RDP (port 3389) for Windows.

3. Storage Settings:

Free Tier allows up to 30 GB of General Purpose SSD (gp2).
Keep default (8 GB) or increase as needed.

## Launch the Instance
1. Review all configurations to ensure they are Free Tier eligible.

2. Click Launch Instance.

3. You will see a confirmation page. Click View Instances to see your new server being initialized.

