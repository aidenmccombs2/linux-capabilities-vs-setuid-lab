# Linux Capabilities vs SetUID Lab

## Overview
This lab compared two different ways of granting privileged access in Linux: traditional SetUID and Linux capabilities. The goal was to understand why giving a program full root privileges can be risky, and how capabilities provide a more secure least-privilege alternative for specific tasks.

## Objective
- Compare SetUID-based privilege escalation with Linux capabilities
- Test how a program behaves with no special privileges, full SetUID root, and scoped capabilities
- Demonstrate least-privilege alternatives for controlled security tasks
- Understand the security trade-offs between broad and limited privilege assignment

## Environment
- Ubuntu Linux VM
- `hping3`
- Small C program for controlled file-access testing
- Linux capability tools (`setcap`, `getcap`)
- GCC

## Tools Used
- `hping3`
- `setcap`
- `getcap`
- `chmod`
- `gcc`
- Linux command line

## Key Tasks Performed

### SetUID vs Capability Testing with hping3
- Installed and tested `hping3` as a normal user
- Confirmed that raw socket operations failed without elevated privileges
- Applied SetUID root to `hping3` and verified that it worked with full root privilege
- Removed SetUID and assigned only `cap_net_raw`
- Verified that `hping3` worked with the specific capability it needed, without full root access

### File Access Testing with a Small Program
- Created and compiled a small test program that attempted to read `/etc/shadow`
- Verified that the program failed as a normal user
- Granted the binary `cap_dac_read_search`
- Confirmed that the program could perform the intended action without using full SetUID root
- Removed the capability afterward to restore default behavior

## Key Findings
- SetUID grants broad privileges and can expose unnecessary risk
- Linux capabilities allow more precise control by granting only the privileges required for a specific task
- `cap_net_raw` was sufficient for controlled raw packet use with `hping3`
- `cap_dac_read_search` allowed controlled file-access testing without full root ownership of the program
- Capabilities better support least-privilege security than full SetUID in many cases

## Key Skills Demonstrated
- Linux privilege management
- Least-privilege security design
- Capability-based access control
- Command-line system administration
- Security testing in a controlled environment
- Technical documentation

## Screenshots

### hping3 Working with Limited Capability
![hping3 Capability Test](screenshots/hping3-capability-test.png)

### File Access Test with Linux Capability
![File Access Test with Linux Capability](screenshots/file-access-capability-test.png)

## What I Learned
This lab helped me understand the difference between giving a program full elevated privileges and giving it only the specific access it needs. The biggest takeaway was that Linux capabilities provide a cleaner least-privilege approach than SetUID for many tasks, which reduces risk while still allowing the intended functionality.
