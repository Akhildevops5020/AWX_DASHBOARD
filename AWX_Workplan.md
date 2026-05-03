# AWX Deployment Workplan (Mac → Ubuntu MicroK8s)

## Objective
Convert a PuTTY `.ppk` key to OpenSSH on macOS, establish SSH access to `ubuntu@54.151.61.199`, deploy AWX on Kubernetes (MicroK8s) using the AWX Operator, expose the AWX web UI, and enable secure local administration from the Mac via an SSH tunnel and kubectl.

## Architecture Summary
- macOS (local): SSH key management, kubectl client, SSH tunnels, optional port-forward for UI.
- Ubuntu host (54.151.61.199): MicroK8s single-node Kubernetes cluster; runs AWX Operator + AWX (web, task, Postgres).
- Networking: NodePorts 30080/30443 for external access; optional local port-forward 18080/18443.

## Prerequisites
- macOS with Homebrew, SSH client, and permission to install CLI tools.
- Access to `/Users/bathiniakhilcharan/Downloads/ctm-2.21.ppk` and its passphrase.
- Ubuntu 24.04 server with Internet egress to quay.io/docker registries; open TCP 22 (SSH), 30080/30443 if you want direct external access.

## Security Notes
- Restrict key file permissions to `600` and `~/.ssh` to `700`.
- The first HTTPS access uses a self-signed cert; consider adding Ingress + cert-manager for a trusted certificate later.
- AWX stores credentials; enable backups and RBAC before production use.

## Detailed Steps

### 1) Convert PPK → OpenSSH on macOS
```
brew install putty
mkdir -p ~/.ssh && chmod 700 ~/.ssh
puttygen /Users/bathiniakhilcharan/Downloads/ctm-2.21.ppk \
  -O private-openssh -o ~/.ssh/ctm-2.21
chmod 600 ~/.ssh/ctm-2.21
# (optional) public key
puttygen /Users/bathiniakhilcharan/Downloads/ctm-2.21.ppk \
  -O public-openssh -o ~/.ssh/ctm-2.21.pub
```

### 2) SSH convenience alias (macOS)
```
cat >> ~/.ssh/config <<'EOF'
Host ctm-ubuntu
  HostName 54.151.61.199
  User ubuntu
  IdentityFile ~/.ssh/ctm-2.21
  IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config
```

### 3) Confirm server access
```
ssh -i ~/.ssh/ctm-2.21 ubuntu@54.151.61.199 'echo Connected: $(uname -a)'
```

### 4) Use MicroK8s on Ubuntu (existing / install if needed)
```
sudo snap install microk8s --classic --channel=1.29/stable  # if missing
sudo microk8s status --wait-ready
sudo microk8s enable dns storage  # already enabled on this host
```

### 5) Install AWX Operator (server side)
- Fetch and apply operator manifests:
```
OPERATOR_VERSION=$(git ls-remote --tags --refs https://github.com/ansible/awx-operator.git \
  | awk -F/ '{print $3}' | sort -V | tail -n1)
rm -rf /tmp/awx-operator
git clone --depth=1 --branch "$OPERATOR_VERSION" https://github.com/ansible/awx-operator.git /tmp/awx-operator
sudo microk8s kubectl apply -k /tmp/awx-operator/config/default
```
- If kube-rbac-proxy image fails, patch to a known-good tag:
```
sudo microk8s kubectl -n awx set image deploy/awx-operator-controller-manager \
  kube-rbac-proxy=quay.io/brancz/kube-rbac-proxy:v0.16.0 \
  awx-manager=quay.io/ansible/awx-operator:2.19.1
sudo microk8s kubectl -n awx rollout status deploy/awx-operator-controller-manager --timeout=10m
```

### 6) Create AWX instance (CR)
```
cat > /tmp/awx.yaml <<'YAML'
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
  namespace: awx
spec:
  service_type: NodePort
  ingress_type: none
YAML
sudo microk8s kubectl create ns awx 2>/dev/null || true
sudo microk8s kubectl apply -f /tmp/awx.yaml
```

### 7) Expose stable NodePorts
```
sudo microk8s kubectl -n awx patch svc awx-service --type merge -p '{
  "spec":{ "type":"NodePort","ports":[
    {"name":"http","port":80,"targetPort":80,"protocol":"TCP","nodePort":30080},
    {"name":"https","port":443,"targetPort":443,"protocol":"TCP","nodePort":30443}
  ]}}
'
```

### 8) macOS: kubectl via SSH tunnel
```
# open tunnel to MicroK8s API
ssh -f -N -L 16443:127.0.0.1:16443 -i ~/.ssh/ctm-2.21 ubuntu@54.151.61.199
# fetch kubeconfig and point it to 127.0.0.1:16443
ssh -i ~/.ssh/ctm-2.21 ubuntu@54.151.61.199 'sudo microk8s config' > ~/.kube/ctm.yaml
sed -E -i '' 's#https://[0-9.]+:16443#https://127.0.0.1:16443#g' ~/.kube/ctm.yaml
KUBECONFIG=~/.kube/ctm.yaml kubectl get nodes
```

### 9) Local port-forward (optional)
```
# choose conflict-free ports if needed
KUBECONFIG=~/.kube/ctm.yaml kubectl -n awx port-forward svc/awx-service 18080:80 18443:443
# open http://127.0.0.1:18080  (or https://127.0.0.1:18443)
```

### 10) Retrieve admin password
```
KUBECONFIG=~/.kube/ctm.yaml kubectl -n awx get secret awx-admin-password \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

## Verification & Observability
- `sudo microk8s kubectl -n awx get pods -w` → web 3/3, task 4/4, postgres 1/1 Running.
- `sudo microk8s kubectl -n awx get svc` → `awx-service` NodePort 30080/30443.
- Access: `http://54.151.61.199:30080` or local PF `http://127.0.0.1:18080`.

## Troubleshooting
- ImagePullBackOff for kube-rbac-proxy → pin to `quay.io/brancz/kube-rbac-proxy:v0.16.0`.
- Connection refused on kubectl → ensure tunnel on 16443 and kubeconfig server set to 127.0.0.1:16443.
- Pending pods → check storage class (MicroK8s `hostpath-storage`) and resources (≥4 vCPU, 8 GB RAM recommended).
- Cert warnings on HTTPS → expected with self-signed; add Ingress + cert-manager for trusted TLS.

## Repositories Referenced
- AWX Operator: https://github.com/ansible/awx-operator
- MicroK8s: https://github.com/canonical/microk8s
- K3s (initial attempt): https://github.com/k3s-io/k3s
- kube-rbac-proxy image: https://quay.io/repository/brancz/kube-rbac-proxy
- AWX Operator image: https://quay.io/repository/ansible/awx-operator
