# Problem Statement 3 – KubeArmor Zero Trust Policy

This task implements a zero-trust security policy for the Kubernetes workload from PS1 using **KubeArmor**.

## Steps
1. Applied zero-trust policy (`zero-trust-kubearmor.yaml`) targeting the workload.
2. Blocked risky process exec (`/bin/bash`, `/bin/sh`), restricted file access, locked down network.
3. Applied the policy:
   ```bash
   kubectl apply -f zero-trust-kubearmor.yaml -n default
   ```
4. Generated violations by attempting:
   - Exec into container shell
   - Writing into `/etc`
   - Unauthorized egress connection
5. Captured screenshot of violations.

## Screenshot
![Policy Violation Screenshot](./screenshots/policy-violation-light.png)

## Deliverables
- `zero-trust-kubearmor.yaml`
- Screenshot showing policy violation logs
