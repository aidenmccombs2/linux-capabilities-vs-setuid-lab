# Findings Summary

## Main Observations
- `hping3` could not send raw packets as a normal user
- Applying SetUID allowed the program to run with full root privilege
- Assigning `cap_net_raw` allowed the required functionality without full SetUID root
- A test program could not read `/etc/shadow` as a normal user
- Assigning `cap_dac_read_search` allowed the intended file access without full root privilege
- Capability-based privilege assignment supported a more limited and controlled access model

## Why It Matters
- SetUID can overgrant privileges and increase risk
- Linux capabilities help reduce attack surface by limiting access to only what is necessary
- Least privilege is more practical when operating-system controls allow fine-grained permissions