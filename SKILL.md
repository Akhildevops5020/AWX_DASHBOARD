# Skill: AWX Operator Install on MicroK8s (Mac + Ubuntu)

## When to Use
Use this skill to deploy AWX (upstream Ansible Tower) onto a single-node MicroK8s cluster on Ubuntu, operated from macOS. It also covers converting PuTTY `.ppk` keys to OpenSSH, setting up SSH tunnels for kubectl, and exposing the AWX web UI.

## Inputs
- macOS path to `.ppk` private key and (optional) passphrase.
- Remote Ubuntu host (public IP/DNS), SSH user.

## Outputs
- OpenSSH key in `~/.ssh/` on macOS.
- AWX Operator + AWX running in `awx` namespace on MicroK8s.
- NodePort 30080/30443 (and optional local port-forward 18080/18443).
- Admin credentials retrievable from Kubernetes secret `awx-admin-password`.

## Steps
1. Convert `.ppk` → OpenSSH (macOS)
   - `brew install putty`
   - `puttygen /path/to/key.ppk -O private-openssh -o ~/.ssh/awx-key && chmod 600 ~/.ssh/awx-key`
   - Optional: export `.pub` with `-O public-openssh`.
2. SSH Alias (macOS)
   - `~/.ssh/config`: `Host ctm-ubuntu` with `HostName`, `User`, `IdentityFile`, `IdentitiesOnly yes`.
3. MicroK8s (Ubuntu)
   - `sudo snap install microk8s --classic --channel=1.29/stable` (if needed)
   - `sudo microk8s status --wait-ready`
   - `sudo microk8s enable dns storage`
4. AWX Operator
   - Determine operator tag: `git ls-remote --tags --refs https://github.com/ansible/awx-operator.git | awk -F/ '{print $3}' | sort -V | tail -n1`
   - `git clone --depth=1 --branch "$OPERATOR_VERSION" https://github.com/ansible/awx-operator.git /tmp/awx-operator`
   - `sudo microk8s kubectl apply -k /tmp/awx-operator/config/default`
   - If sidecar pull fails, patch: `kube-rbac-proxy=quay.io/brancz/kube-rbac-proxy:v0.16.0`
5. AWX Instance (CR)
   - `sudo microk8s kubectl create ns awx || true`
   - Apply CR with NodePort service:
```
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
  namespace: awx
spec:
  service_type: NodePort
  ingress_type: none
```
6. Expose Fixed NodePorts
   - Patch `awx-service` to `80:30080`, `443:30443`.
7. macOS kubectl via SSH Tunnel
   - `ssh -f -N -L 16443:127.0.0.1:16443 -i ~/.ssh/awx-key user@host`
   - `ssh user@host 'sudo microk8s config' > ~/.kube/ctm.yaml`
   - Replace server to `https://127.0.0.1:16443` and run `kubectl` using `KUBECONFIG=~/.kube/ctm.yaml`.
8. Port-Forward (optional)
   - `KUBECONFIG=~/.kube/ctm.yaml kubectl -n awx port-forward svc/awx-service 18080:80 18443:443`
9. Admin Password
   - `KUBECONFIG=~/.kube/ctm.yaml kubectl -n awx get secret awx-admin-password -o jsonpath='{.data.password}' | base64 -d; echo`

## Validation
- `kubectl -n awx get pods` shows `awx-web` (3/3), `awx-task` (4/4), `postgres` (1/1) Running.
- UI reachable at `http://server:30080` or `http://127.0.0.1:18080`.

## Troubleshooting
- `ImagePullBackOff` for `kube-rbac-proxy` → pin to `quay.io/brancz/kube-rbac-proxy:v0.16.0`.
- `localhost:8080` errors with kubectl → ensure tunnel and kubeconfig server `127.0.0.1:16443`.
- Pending pods → verify default StorageClass, cluster resources, and Internet egress to quay.io.

## References
- AWX Operator: https://github.com/ansible/awx-operator
- MicroK8s: https://github.com/canonical/microk8s
- kube-rbac-proxy: https://quay.io/repository/brancz/kube-rbac-proxy
