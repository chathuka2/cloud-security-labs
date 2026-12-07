# Day 6: AWS VPC Security & Network Isolation

## What I Built
- Created `Day6-Security-VPC` (`10.0.0.0/16`) with `Public-Subnet-1` (`10.0.1.0/24`) and `Private-Subnet-1` (`10.0.2.0/24`).
- Attached `Day6-IGW` and configured `Public-RT` (`0.0.0.0/0` to IGW) and `Private-RT` (local traffic only).
- Set up Security Group chaining (`Web-Tier-SG` -> `DB-Tier-SG` on port `3306`).
- Created `Private-Subnet-NACL` and documented sandbox IAM restrictions (`AccessDenied` on `ec2:ReplaceNetworkAclAssociation` and `ec2:ReplaceNetworkAclEntry`).

## Screenshots
- ![VPC Resource Map](./vpc-resource-map.png)<img width="1920" height="1080" alt="Screenshot (1051)" src="https://github.com/user-attachments/assets/caa536a1-ef17-4b74-92fd-70f0052187d6" /><img width="1920" height="1080" alt="Screenshot (1052)" src="https://github.com/user-attachments/assets/40cf3c61-538a-4e69-b63f-96dce39be706" />


- ![Security Group Chaining](./sg-chaining.png)<img width="1920" height="1080" alt="Screenshot (1053)" src="https://github.com/user-attachments/assets/a4d1556e-a51f-4ff7-aa0c-56a35993c89a" />


