# Lab Report: EC2 Web Server Failure & Recovery

## What Broke

- Apache service was stopped
- index.html file was deleted
- Folder permissions were misconfigured

## What I Did

- Restarted Apache
- Recreated missing file
- Restored directory permissions

## What I Learned

- How to manage EC2 servers via CLI
- How to simulate and fix real service failures
- How Apache behaves under missing file and permission scenarios
- How to test and verify system recovery using curl

## Tools Used

- AWS CLI
- EC2 (Amazon Linux 2)
- Apache Web Server
- curl
- SSH
