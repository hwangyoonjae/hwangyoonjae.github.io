---
layout: post
title: "Kubespray를 통하여 Kubernetes 클러스터 설치하기"
date: 2026-06-25
categories: [Kubernetes]
tags: [Kubernetes, Kubespray]
image: /assets/img/post-title/kubernetes-wallpaper.jpg
---

## 1. Kubesparay 세팅하기 :
### 1.1 Kubespray 다운로드 :

> 필자는 On-premise 환경에서 1.35.x 버전의 클러스터를 구축할 예정입니다.
{: .prompt-info}

- 외부망 서버에서 Kubespray를 다운받아 Kubespray 서버에 업로드합니다.

```bash
$ git clone -b release-2.31 https://github.com/kubernetes-sigs/kubespray.git
$ cd kubespray
# 또는
$ wget https://github.com/kubernetes-sigs/kubespray/archive/refs/tags/v2.31.0.tar.gz
$ tar -xzf v2.31.0.tar.gz
```

* * *

### 1.2 Python 환경 준비하기 :

- 외부망 서버에서 Python을 다운받아 Kubespray 서버에 업로드합니다.

```bash
$ dnf download -y python3 python3-pip --resolve
# kubespray 서버에 파일 업로드 후
$ dnf install --disablerepo=* ./*.rpm
```

* * *

- 가상환경을 생성하여 Python의 필요한 패키지를 다운로드하여 Kubespray 서버에 업로드합니다.

```bash
$ cd /root/kubespray/
$ python3 -m venv venv
$ source venv/bin/activate

$ pip download \
-r requirements.txt \
-d python-packages

# kubespray 서버에 파일 업로드 후
$ pip install -r requirements.txt
```

* * *

### 1.3 컨테이너 이미지 목록 생성하기 :

- 컨테이너 이미지 목록을 생성합니다.

```bash
$ cd /root/kubespray
$ ./contrib/offline/generate_list.sh
```

* * *

- 이미지 목록 결과를 확인합니다.

```bash
$ cat ./contrib/offline/temp/images.list
$ cat ./contrib/offline/temp/files.list
```

* * *

### 1.4 컨테이너 이미지 다운로드 :

- 외부망에서 컨테이너 이미지 다운 및 저장하는 스크립트를 생성하여 실행합니다.

```bash
$ vi save-kubespray-images.sh

### 이미지 다운로드 스크립트
#!/bin/bash

set -e

IMAGE_LIST="contrib/offline/temp/images.list"
SAVE_DIR="/root/kubespray-offline-images"

mkdir -p "${SAVE_DIR}"

echo "=================================================="
echo " Kubernetes Offline Image Download"
echo "=================================================="

echo ""
echo "[1/3] Pull, save, and remove images..."

while read image
do
    [ -z "$image" ] && continue

    filename=$(echo "$image" | sed 's|/|_|g' | sed 's|:|_|g')

    echo ""
    echo "--------------------------------------------------"
    echo "Image : $image"
    echo "Tar   : ${SAVE_DIR}/${filename}.tar"
    echo "--------------------------------------------------"

    echo "  -> Pulling..."
    docker pull "$image"

    echo "  -> Saving to tar..."
    echo "     저장중입니다. 잠시 기다려주세요..."
    docker save -o "${SAVE_DIR}/${filename}.tar" "$image"

    echo "  -> Removing local image..."
    docker rmi "$image" >/dev/null 2>&1 || true

    echo "  -> Completed: ${filename}.tar"

done < "$IMAGE_LIST"

echo ""
echo "[2/3] Generated tar files:"
ls -lh "${SAVE_DIR}"/*.tar

echo ""
echo "[3/3] Completed Successfully"
echo "Save Directory : ${SAVE_DIR}"
```

```bash
$ chmod +x save-kubespray-images.sh
$ ./save-kubespray-images.sh
```

* * *

### 1.5 컨테이너 이미지 업로드 :

- 외부망에서 컨테이너 이미지 다운받은 파일을 Harbor 서버에 Push합니다.

```bash
$ vi container-image-push.sh

### 컨테이너 이미지 업로드 후 아래 스트립트 생성하여 실행합니다.
#!/bin/bash

set -e

# Harbor 정보
HARBOR_URL="harbor.test.com"
PROJECT="kubespray"
USERNAME="admin"
PASSWORD="qwe1212!Q"

# tar 파일 위치
IMAGE_DIR="/root/kubespray-offline-images"

echo "=================================================="
echo " Harbor Image Upload"
echo "=================================================="

echo ""
echo "Logging in to Harbor..."

echo "${PASSWORD}" | docker login "${HARBOR_URL}" \
-u "${USERNAME}" \
--password-stdin

echo ""

for tar in ${IMAGE_DIR}/*.tar
do
    echo "--------------------------------------------------"
    echo "Load : ${tar}"

    docker load -i "${tar}"

    IMAGE=$(docker load -i "${tar}" 2>/dev/null | awk -F': ' '/Loaded image:/ {print $2}')

    if [ -z "$IMAGE" ]; then
        IMAGE=$(docker image ls --format "{{.Repository}}:{{.Tag}}" | head -1)
    fi

    IMAGE_NAME=$(echo "${IMAGE}" | cut -d'/' -f2-)

    NEW_IMAGE="${HARBOR_URL}/${PROJECT}/${IMAGE_NAME}"

    echo "Original : ${IMAGE}"
    echo "Tag      : ${NEW_IMAGE}"

    docker tag "${IMAGE}" "${NEW_IMAGE}"

    echo "Push..."

    docker push "${NEW_IMAGE}"

    echo "Remove Local Image..."

    docker rmi "${IMAGE}" >/dev/null 2>&1 || true
    docker rmi "${NEW_IMAGE}" >/dev/null 2>&1 || true

    echo "Completed."

    echo ""

done

echo "=================================================="
echo "Upload Complete"
echo "=================================================="
```

```bash
$ ./container-image-push.sh
```

* * *

### 1.6 Kubespray 사용되는 RPM 파일 다운로드 :

- 외부망에서 RPM 파일들을 다운받습니다.

```bash
$ dnf download --resolve --alldeps \
bash-completion \
conntrack \
container-selinux \
curl \
device-mapper-libs \
e2fsprogs \
ebtables \
iproute \
iptables \
ipvsadm \
libseccomp \
nss \
openssl \
rsync \
socat \
tar \
unzip \
xfsprogs

# kubespray 서버에 파일 업로드 후
$ dnf install --disablerepo=* *.rpm
```

* * *

### 1.7 inventory 생성하기 :

```bash
$ cp -rf inventory/sample inventory/mycluster
```

```bash
$ vi inventory/mycluster/inventory.ini

# 아래와 같이 기입
[registry]
harbor ansible_host=192.168.100.115

[kube_control_plane]
k8s-master1 ansible_host=192.168.100.111

[etcd:children]
kube_control_plane

[kube_node]
k8s-worker1 ansible_host=192.168.100.112
k8s-worker2 ansible_host=192.168.100.113
k8s-worker3 ansible_host=192.168.100.114

[k8s_cluster:children]
kube_control_plane
kube_node
```

* * *

### 1.8  설정하기 :

```bash
$ vi inventory/mycluster/group_vars/all/offline.yml

# 아래와 같이 설정
registry_host: harbor.test.com
registry_ip: "192.168.100.115" # 새로 추가
kube_image_repo: "{{ registry_host }}/kubespray"
gcr_image_repo: "{{ registry_host }}/kubespray"
github_image_repo: "{{ registry_host }}l/kubespray"
docker_image_repo: "{{ registry_host }}"
quay_image_repo: "{{ registry_host }}/kubespray"
```

```bash
$ vi inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml

# 아래와 같이 설정
kube_version: "1.35.4"
kube_version_min_required: "1.35.0"
container_manager: crio
kube_network_plugin: cilium

kubernetes_rpm_base_dir: "/root/kubernetes"
kubernetes_rpm_dir: "{{ kubernetes_rpm_base_dir }}/{{ kube_version | regex_replace('^v', '') }}"
```

* * *

### 1.8 pre-install.yml 생성하기 :

- ansible을 통해서 kubernetes 설치할 내용을 작성합니다.

```yml
---
- name: Offline RPM Install
  hosts: k8s_cluster
  become: true
  gather_facts: true
  any_errors_fatal: true
  tasks:
    - name: Check conntrack package
      command: rpm -q conntrack-tools
      register: conntrack_installed
      failed_when: false
      changed_when: false

    - name: Create Kubespray dependency RPM directory
      file:
        path: "{{ kubespray_rpm_dst_dir }}"
        state: directory
        mode: "0755"
      when: conntrack_installed.rc != 0

    - name: Copy Kubespray dependency RPM files
      copy:
        src: "{{ kubespray_rpm_src_dir }}/"
        dest: "{{ kubespray_rpm_dst_dir }}/"
      when: conntrack_installed.rc != 0

    - name: Install Kubespray dependency RPM packages
      shell: |
        dnf install -y {{ kubespray_rpm_dst_dir }}/*.rpm --disablerepo="*"
      args:
        executable: /bin/bash
      when: conntrack_installed.rc != 0

    - name: Check kubelet package
      command: rpm -q kubelet
      register: kubelet_installed
      failed_when: false
      changed_when: false

    - name: Create Kubernetes RPM directory
      file:
        path: "{{ kubernetes_rpm_dst_dir }}"
        state: directory
        mode: "0755"
      when: kubelet_installed.rc != 0

    - name: Copy Kubernetes RPM files
      copy:
        src: "{{ kubernetes_rpm_src_dir }}/"
        dest: "{{ kubernetes_rpm_dst_dir }}/"
      when: kubelet_installed.rc != 0

    - name: Install Kubernetes RPM packages
      shell: |
        dnf install -y {{ kubernetes_rpm_dst_dir }}/*.rpm --disablerepo="*"
      args:
        executable: /bin/bash
      when: kubelet_installed.rc != 0

    - name: Enable kubelet
      systemd:
        name: kubelet
        enabled: true
        daemon_reload: true

    - name: Add inventory hosts to /etc/hosts
      ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: "^{{ hostvars[item].ansible_host }}\\s"
        line: "{{ hostvars[item].ansible_host }} {{ item }} {{ item }}.local"
        state: present
      loop: "{{ groups['k8s_cluster'] }}"

    - name: Add Harbor registry to /etc/hosts
      ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: "^{{ registry_ip }}\\s+{{ registry_host }}$"
        line: "{{ registry_ip }} {{ registry_host }}"
        state: present

- name: Fetch Harbor certificate to test server
  hosts: registry
  become: true
  gather_facts: false

  tasks:
    - name: Archive Harbor cert directory
      ansible.builtin.archive:
        path: "{{ harbor_cert_dir }}"
        dest: "/tmp/{{ registry_host }}-certs.tar.gz"
        format: gz

    - name: Fetch Harbor cert archive to test server
      ansible.builtin.fetch:
        src: "/tmp/{{ registry_host }}-certs.tar.gz"
        dest: "/tmp/{{ registry_host }}-certs.tar.gz"
        flat: true

- name: Copy Harbor certificate to master and worker nodes
  hosts: k8s_cluster
  become: true
  gather_facts: false

  tasks:
    - name: Create /etc/containers/certs.d directory
      ansible.builtin.file:
        path: "{{ container_cert_dir }}"
        state: directory
        mode: "0755"

    - name: Copy Harbor cert archive from test server to node
      ansible.builtin.copy:
        src: "/tmp/{{ registry_host }}-certs.tar.gz"
        dest: "/tmp/{{ registry_host }}-certs.tar.gz"
        mode: "0644"

    - name: Extract Harbor cert directory to /etc/containers/certs.d
      ansible.builtin.unarchive:
        src: "/tmp/{{ registry_host }}-certs.tar.gz"
        dest: "{{ container_cert_dir }}"
        remote_src: true

    - name: Restart CRI-O
      ansible.builtin.systemd:
        name: crio
        state: restarted
      ignore_errors: true
```

* * *

- kubernetes 설치 작업에서 사전에 작업해야하는 yml파일을 생성합니다.

```bash
$ vi cluster.yml
```

```yml
--
- name: Kubernetes RPM Setting
  import_playbook: pre-install-rpms.yml

- name: Install Kubernetes
  import_playbook: playbooks/cluster.yml
```

* * *

## 2. Kubesparay로 Kubernetes 클러스터 설치하기 :

- ansible-playbook 명령어로 설치 진행합니다.

```bash
$ ansible-playbook \
  -i inventory/mycluster/inventory.ini \
  cluster.yml \
  -b
```

* * *

> 위 과정 실행 시 아래와 같이 에러 발생하는 경우 작업 진행하시면됩니다.
{: .prompt-warning}

### 2.1 SSH 키 인증 오류 :

![kubespay 실행 시 ssh 키 에러 발생](/assets/img/post/kubernetes/kubespay%20실행%20시%20ssh%20키%20에러%20발생.png)

```bash
$ vi copy-ssh-key.sh

# 아래 내용 작성
#!/bin/bash
set -euo pipefail

USER="root"
PASSWORD='root_비밀번호' # Ex) test1234

NODES=(
  "[IP 목록]"
  "[IP 목록]"
  "[IP 목록]"
)

if [ ! -f ~/.ssh/id_rsa ]; then
  ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
fi

dnf install -y sshpass || true

for node in "${NODES[@]}"; do
  echo "Copy SSH key to ${node}"

  sshpass -p "${PASSWORD}" ssh-copy-id \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    "${USER}@${node}"
done

echo "SSH key copy completed."
```

* * *

### 2.2 cilium envoy 체크썸이 달라 파드 생성 실패 :

![cilium envoy 이미지 오류](/assets/img/post/kubernetes/cilium%20envoy%20이미지%20오류.png)

- 파일 백업 후 체크썸 설정 부분을 전부 비웁니다.

```bash
$ vi roles/network_plugin/cilium/tasks/apply.yml

# 아래 내용 작성
- name: Cilium | Install
  environment: "{{ proxy_env }}"
  ansible.builtin.shell: |
    {{ bin_dir }}/cilium {{ cilium_action }} \
      --version {{ cilium_version }} \
      -f {{ kube_config_dir }}/cilium-values.yaml \
      -f {{ kube_config_dir }}/cilium-extra-values.yaml \
      {{ cilium_install_extra_flags }} \
      --dry-run > {{ kube_config_dir }}/cilium-render.yaml
  args:
    executable: /bin/bash
  when: inventory_hostname == groups['kube_control_plane'][0]

- name: Cilium | Remove image digest
  ansible.builtin.shell: |
    sed -i -E 's/@sha256:[a-f0-9]+//g' {{ kube_config_dir }}/cilium-render.yaml
  args:
    executable: /bin/bash
  when: inventory_hostname == groups['kube_control_plane'][0]

- name: Cilium | Apply manifest
  ansible.builtin.command: "{{ kubectl }} apply -f {{ kube_config_dir }}/cilium-render.yaml"
  when: inventory_hostname == groups['kube_control_plane'][0]
```

* * *