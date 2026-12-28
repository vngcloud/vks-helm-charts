![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=Helm&labelColor=0F1689) ![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white) ![Github Pages](https://img.shields.io/badge/github%20pages-121013?style=for-the-badge&logo=github&logoColor=white) ![Shell Script](https://img.shields.io/badge/shell_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)

# VngCloud BlockStorage CSI Driver

![prod-env](https://badgen.net/badge/PRODUCTION/environment/blue?icon=github)

<hr>

# 1. Installation

## 1.1. Prerequisites

- Helm 3.0+
- `KUBECONFIG` environment variable pointing to the `.kubeconfig` file with access to your Kubernetes cluster.

### Kubernetes compatibility

| Kubernetes | Chart version | Helm flag |
|---|---|---|
| 1.29 and later | 2.0.4 and later | none (latest) |
| 1.26.12 to 1.28 | 1.2.x | `--version "~1.2.0"` |

- Chart 2.0.0 to 2.0.3 only installs on Kubernetes 1.34 and later.
- Helm does not pick an older chart for an older cluster: without `--version` it takes the latest one and stops with `chart requires kubeVersion`. Pass the flag above to both `helm install` and `helm upgrade`.
- `VolumeAttributesClass` (section 2.2) needs Kubernetes 1.34 and later.

## 1.2. Install `vngcloud-blockstorage-csi-driver` on Kubernetes clusters

- Following the below steps to install `vngcloud-blockstorage-csi-driver` on your Kubernetes cluster:

  - **Step 1**: Add the `vks-helm-charts` Helm repository:

    ```bash=
    helm repo add vks-helm-charts https://vngcloud.github.io/vks-helm-charts
    helm repo update
    ```

  - **Step 2**: Install `vngcloud-blockstorage-csi-driver`:

    ```bash=
    VNGCLOUD_CLIENT_ID=<put-your-client-id>
    VNGCLOUD_CLIENT_SECRET=<put-your-client-secret>
    VNGCLOUD_VKS_CLUSTER_ID=<put-your-vks-cluster-id>  # Optional

    helm install vngcloud-blockstorage-csi-driver vks-helm-charts/vngcloud-blockstorage-csi-driver \
      --replace --namespace kube-system \
      --set vngcloudAccessSecret.keyId=${VNGCLOUD_CLIENT_ID} \
      --set vngcloudAccessSecret.accessKey=${VNGCLOUD_CLIENT_SECRET} \
      --set vngcloudAccessSecret.vksClusterId=${VNGCLOUD_VKS_CLUSTER_ID}  # Optional
    ```

## 1.3. Upgrade

- Upgrade `vngcloud-blockstorage-csi-driver` to `latest` version.
  ```bash
  helm upgrade vngcloud-blockstorage-csi-driver vks-helm-charts/vngcloud-blockstorage-csi-driver -n kube-system
  ```

## 1.4. Uninstall

- Uninstall `vngcloud-blockstorage-csi-driver` from your Kubernetes cluster.
  ```bash
  helm uninstall vngcloud-blockstorage-csi-driver -n kube-system
  ```

# 2. Other features

## 2.1. Enable Snapshot feature

- To enable the snapshot feature, you **MUST** install the `vngcloud-snapshot-controller` along with the `vngcloud-blockstorage-csi-driver` Helm chart, as follows:
  ```bash=
  helm install vngcloud-snapshot-controller vks-helm-charts/vngcloud-snapshot-controller \
    --replace --namespace kube-system
  ```

## 2.2. Change the volume type of a PVC (VolumeAttributesClass)

- Kubernetes 1.34+ changes the volume type of an existing PVC through a `VolumeAttributesClass`, with no extra sidecar. The volume stays attached and the pod keeps running.
- The class takes one parameter, `type`, with the same value as the `type` of a StorageClass: a volume type name such as `ssd-iops3000` or a volume type ID (`vtype-...`). The key `volume-type` is accepted too. Any other key makes the change fail with `InvalidArgument`, reported as an event on the PVC.

  ```yaml
  apiVersion: storage.k8s.io/v1
  kind: VolumeAttributesClass
  metadata:
    name: nvme-iops5000
  driverName: bs.csi.vngcloud.vn
  parameters:
    type: nvme-iops5000
  ```

- Switch a PVC to the class, then wait for `status.currentVolumeAttributesClassName` to show it:
  ```bash=
  kubectl patch pvc <pvc-name> --type merge -p '{"spec":{"volumeAttributesClassName":"nvme-iops5000"}}'
  kubectl get pvc <pvc-name> -o jsonpath='{.status.currentVolumeAttributesClassName}'
  ```

- A PVC created with `volumeAttributesClassName` gets the class's volume type instead of the StorageClass's.
- A volume in use can only move to another IOPS tier of the same disk family, for example `nvme-iops5000` to `nvme-iops10000`. Moving between `ssd-*` and `nvme-*` is a migration, which vServer only runs on a detached volume. Scale the workload to 0 first, then switch the class, and keep the workload at 0 until `status.currentVolumeAttributesClassName` shows the new class; then scale it back up. If the class is switched while a pod uses the volume, the change stays in progress and the PVC events show `FailedPrecondition` with `volume must be detached`; csi-resizer retries it with a backoff that grows up to 30 minutes, so after scaling to 0 the migration may only start at the next retry. Deleting the pod alone is not enough: a Deployment or StatefulSet attaches the volume again before the retry comes.
- The older way, the PVC annotation `bs.csi.vngcloud.vn/volume-type` read by the volume-modifier sidecar, needs `--set controller.volumeModificationFeature.enabled=true`. It is the only way below Kubernetes 1.34. The sidecar is off by default since chart 2.0.3, so set this value when you upgrade from an earlier chart and still use the annotation.
