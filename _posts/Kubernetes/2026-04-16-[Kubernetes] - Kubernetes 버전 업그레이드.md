---
layout: post
title: "Kubernetes 버전 업그레이드"
date: 2026-04-16
categories: [Kubernetes]
tags: [Kubernetes, 리소스]
image: /assets/img/post-title/kubernetes-wallpaper.jpg
---

## 1. 컨테이너 이미지 및 설치 파일 준비하기 :
### 1.1 컨테이너 이미지 준비하기 :
- 쿠버네티스 버전별 컨테이너 목록 조회합니다.

```bash
$ kubeadm config images list --kubernetes-version v{KUBERNETES_VERSION}
```

![쿠버네티스 버전별 컨테이너 목록 조회](/assets/img/post/kubernetes/쿠버네티스%20버전별%20컨테이너%20목록%20조회.png)

* * *

- 쿠버네티스 컨테이너 이미지 다운 및 저장합니다.

> 아래 과정은 예시이며, 필요 시 사용해야하는 버전별로 인터넷이 되는 환경에서 다운받으시면 됩니다.
{: .prompt-warning}

```bash
# 컨테이너 이미지 다운로드
$ docker pull registry.k8s.io/kube-apiserver:v1.30.14
$ docker pull registry.k8s.io/kube-controller-manager:v1.30.14
$ docker pull registry.k8s.io/kube-scheduler:v1.30.14
$ docker pull registry.k8s.io/kube-proxy:v1.30.14
```
```bash
# 컨테이너 이미지 저장
docker save -o registry.k8s.io-kube-apiserver-v1.30.14.tar           registry.k8s.io/kube-apiserver:v1.30.14
docker save -o registry.k8s.io-kube-controller-manager-v1.30.14.tar  registry.k8s.io/kube-controller-manager:v1.30.14
docker save -o registry.k8s.io-kube-scheduler-v1.30.14.tar           registry.k8s.io/kube-scheduler:v1.30.14
docker save -o registry.k8s.io-kube-proxy-v1.30.14.tar               registry.k8s.io/kube-proxy:v1.30.14
```

* * *

### 1.2 컨테이너 설치파일 준비하기 :
- 쿠버네티스 Repo 생성하는 스트립트를 생성합니다.

```bash
$ vi create_kubernetes_repo.sh
```
```bash
#!/bin/bash

VERSIONS=("1.30" "1.31" "1.32" "1.33" "1.34" "1.35" "1.36" "1.37")

# Kubernetes Repository
for v in "${VERSIONS[@]}"; do
  cat <<EOF > /etc/yum.repos.d/kubernetes-${v}.repo
[kubernetes-${v}]
name=Kubernetes ${v}
baseurl=https://pkgs.k8s.io/core:/stable:/v${v}/rpm/
enabled=1    # 0: 비활성화 / 1: 활성화
gpgcheck=0
EOF
done

# CRI-O Repository
for v in "${VERSIONS[@]}"; do
cat <<EOF > /etc/yum.repos.d/crio-${v}.repo
[cri-o-${v}]
name=CRI-O ${v}
baseurl=https://download.opensuse.org/repositories/isv:/cri-o:/stable:/v${v}/rpm/
enabled=1
gpgcheck=0
EOF
done

```

* * *

- 쿠버네티스 RPM 다운로드 스크립트를 생성합니다.

```bash
$ vi create_kubernetes_rpm.sh
```
```bash
#!/usr/bin/env bash
set -Eeuo pipefail

VERSIONS=(
  "1.31.14"
  "1.32.13"
  "1.33.13"
  "1.34.11"
  "1.35.9"
  "1.36.5"
  "1.37.1"
)

# 기본값: 실행한 디렉토리 아래에 버전별 폴더 생성
BASE_DIR="${BASE_DIR:-$(pwd)}"

ARCH="$(uname -m)"
case "$ARCH" in
  x86_64|aarch64) PKG_ARCH="$ARCH" ;;
  *) echo "[ERROR] 지원하지 않는 아키텍처: $ARCH" >&2; exit 1 ;;
esac

for cmd in dnf awk sort find tee; do
  command -v "$cmd" >/dev/null 2>&1 || { echo "[ERROR] 필수 명령 없음: $cmd" >&2; exit 1; }
done

# dnf download 명령은 dnf-plugins-core 패키지가 제공
if ! dnf download --help >/dev/null 2>&1; then
  echo "[ERROR] 'dnf download' 명령을 사용할 수 없습니다. dnf-plugins-core 설치를 확인하세요." >&2
  exit 1
fi

mkdir -p "$BASE_DIR"
SUCCESS=()
FAILED=()

# repoquery 출력: name|version|release|arch
# 요청한 정확한 버전이 존재하면 그 버전의 가장 높은 release를 선택
query_exact() {
  local repo_id="$1" repo_url="$2" pkg="$3" wanted="$4"
  dnf -q --disablerepo='*' \
    --repofrompath="${repo_id},${repo_url}" \
    --enablerepo="$repo_id" --disableexcludes=all \
    repoquery --available \
    --qf '%{name}|%{version}|%{release}|%{arch}' "$pkg" \
    | awk -F '|' -v p="$pkg" -v v="$wanted" -v a="$PKG_ARCH" \
      '$1==p && $2==v && $4==a { print $3 "|" $1 "-" $2 "-" $3 "." $4 }' \
    | sort -t '|' -k1,1V | tail -n 1 | cut -d '|' -f2-
}

# 동일 마이너 버전 저장소 내 최신 패키지 선택
query_latest() {
  local repo_id="$1" repo_url="$2" pkg="$3"
  dnf -q --disablerepo='*' \
    --repofrompath="${repo_id},${repo_url}" \
    --enablerepo="$repo_id" --disableexcludes=all \
    repoquery --available \
    --qf '%{name}|%{version}|%{release}|%{arch}' "$pkg" \
    | awk -F '|' -v p="$pkg" -v a="$PKG_ARCH" \
      '$1==p && $4==a {print $2 "-" $3 "|" $1 "-" $2 "-" $3 "." $4}' \
    | sort -t '|' -k1,1V | tail -n 1 | cut -d '|' -f2-
}

for ver in "${VERSIONS[@]}"; do
  minor="${ver%.*}"
  K8S_REPO="k8s-${minor}"
  CRIO_REPO="crio-${minor}"
  K8S_URL="https://pkgs.k8s.io/core:/stable:/v${minor}/rpm/"
  CRIO_URL="https://download.opensuse.org/repositories/isv:/cri-o:/stable:/v${minor}/rpm/"
  target_dir="${BASE_DIR}/${ver}"
  mkdir -p "$target_dir"
  if find "$target_dir" -maxdepth 1 -type f -name "*.rpm" -print -quit | grep -q .; then
    echo "[WARN] $target_dir 에 이전 RPM 파일이 존재합니다. 필요 시 새 폴더에서 실행하세요."
  fi
  log_file="${target_dir}/download.log"
  printf '\n========== Kubernetes %s / CRI-O %s (%s) ==========\n' "$ver" "$minor" "$PKG_ARCH" | tee "$log_file"

  # 조회 중 네트워크 오류가 나더라도 해당 버전을 실패로 기록하고 다음 버전 진행
  kubeadm_pkg="$(query_exact "$K8S_REPO" "$K8S_URL" kubeadm "$ver")" || kubeadm_pkg=""
  kubelet_pkg="$(query_exact "$K8S_REPO" "$K8S_URL" kubelet "$ver")" || kubelet_pkg=""
  kubectl_pkg="$(query_exact "$K8S_REPO" "$K8S_URL" kubectl "$ver")" || kubectl_pkg=""
  cri_tools_pkg="$(query_latest "$K8S_REPO" "$K8S_URL" cri-tools)" || cri_tools_pkg=""
  cni_pkg="$(query_latest "$K8S_REPO" "$K8S_URL" kubernetes-cni)" || cni_pkg=""
  crio_pkg="$(query_latest "$CRIO_REPO" "$CRIO_URL" cri-o)" || crio_pkg=""

  printf 'kubeadm=%s\nkubelet=%s\nkubectl=%s\ncri-tools=%s\nkubernetes-cni=%s\ncri-o=%s\n' \
    "${kubeadm_pkg:-NOT_FOUND}" "${kubelet_pkg:-NOT_FOUND}" \
    "${kubectl_pkg:-NOT_FOUND}" "${cri_tools_pkg:-NOT_FOUND}" \
    "${cni_pkg:-NOT_FOUND}" "${crio_pkg:-NOT_FOUND}" \
    | tee "${target_dir}/selected-packages.txt" | tee -a "$log_file"

  if [[ -z "$kubeadm_pkg" || -z "$kubelet_pkg" || -z "$kubectl_pkg" || \
        -z "$cri_tools_pkg" || -z "$cni_pkg" || -z "$crio_pkg" ]]; then
    echo "[FAIL] $ver: 필요한 패키지를 조회하지 못했습니다." | tee -a "$log_file"
    FAILED+=("$ver (package lookup)")
    continue
  fi

  repo_args=(
    --disablerepo='*'
    --repofrompath="${K8S_REPO},${K8S_URL}"
    --repofrompath="${CRIO_REPO},${CRIO_URL}"
    --enablerepo="$K8S_REPO"
    --enablerepo="$CRIO_REPO"
    --disableexcludes=all
  )

  pkgs=("$kubeadm_pkg" "$kubelet_pkg" "$kubectl_pkg" \
        "$cri_tools_pkg" "$cni_pkg" "$crio_pkg")

  echo "[INFO] Downloading only the six selected RPM packages..." | tee -a "$log_file"
  if dnf -y "${repo_args[@]}" download \
      --destdir="$target_dir" "${pkgs[@]}" 2>&1 | tee -a "$log_file"; then
    find "$target_dir" -maxdepth 1 -type f -name '*.rpm' -printf '%f\n' | sort \
      > "${target_dir}/rpm-list.txt"
    rpm_count="$(wc -l < "${target_dir}/rpm-list.txt")"
    echo "[OK] $ver: ${rpm_count} RPM(s)" | tee -a "$log_file"
    SUCCESS+=("$ver")
  else
    echo "[FAIL] $ver: RPM 다운로드 실패" | tee -a "$log_file"
    FAILED+=("$ver (download)")
  fi
done

printf '\n========== SUMMARY ==========\n'
printf 'SUCCESS (%s): %s\n' "${#SUCCESS[@]}" "${SUCCESS[*]:-none}"
printf 'FAILED  (%s): %s\n' "${#FAILED[@]}" "${FAILED[*]:-none}"
printf 'Base directory: %s\n' "$BASE_DIR"

if (( ${#FAILED[@]} > 0 )); then
  exit 1
fi
```

* * *

> 위 스크립트 실행 후, Crio 설치파일 다운이 안될 경우 아래 과정을 진행하시면됩니다.
{: .prompt-warning}

- 아래 URL 접속하여 Crio RPM 파일을 다운받습니다.

> * [Crio RPM 파일 다운로드](https://download.opensuse.org/repositories/isv:/cri-o:/stable:/ "Crio RPM 파일 다운로드")

![Crio RPM 파일 다운로드](/assets/img/post/kubernetes/Crio%20RPM%20파일%20다운받기.png)

* * *

## 2. 쿠버네티스 업그레이드 진행하기 :
### 2.1 컨테이너 이미지 Harbor 업로드하기 :
- ***“1.1 컨테이너 이미지 준비하기”***에서 다운받은 이미지를 Harbor 서버에 업로드하여 이미지 푸쉬합니다.

```bash
# 이미지 로드
docker load -i registry.k8s.io-kube-apiserver-v1.31.14.tar          
docker load -i registry.k8s.io-kube-controller-manager-v1.31.14.tar 
docker load -i registry.k8s.io-kube-scheduler-v1.31.14.tar          
docker load -i registry.k8s.io-kube-proxy-v1.31.14.tar

# 이미지 태그 변경
docker tag registry.k8s.io/kube-apiserver:v1.31.14          harbor.kwater.paas.or.kr/library/kubernetes-install/kube-apiserver:v1.31.14         
docker tag registry.k8s.io/kube-controller-manager:v1.31.14 harbor.kwater.paas.or.kr/library/kubernetes-install/kube-controller-manager:v1.31.14
docker tag registry.k8s.io/kube-scheduler:v1.31.14          harbor.kwater.paas.or.kr/library/kubernetes-install/kube-scheduler:v1.31.14         
docker tag registry.k8s.io/kube-proxy:v1.31.14              harbor.kwater.paas.or.kr/library/kubernetes-install/kube-proxy:v1.31.14    

# 이미지 푸쉬
docker push harbor.kwater.paas.or.kr/library/kubernetes-install/kube-apiserver:v1.31.14         
docker push harbor.kwater.paas.or.kr/library/kubernetes-install/kube-controller-manager:v1.31.14
docker push harbor.kwater.paas.or.kr/library/kubernetes-install/kube-scheduler:v1.31.14         
docker push harbor.kwater.paas.or.kr/library/kubernetes-install/kube-proxy:v1.31.14       
```

> 위 과정은 예시이며, 필요 시 사용해야하는 버전별로 이미지 푸쉬하시면됩니다.
{: .prompt-warning}

* * *

### 2.2 ETCD 백업하기 :

> Master Node에서 진행합니다.
{: .prompt-tip}

- etcd 컨테이너 찾아서 접속합니다.

```bash
# etcd 컨테이너 찾기
$ crictl ps | grep etcd

# etcdctl 컨테이너 접속
$ crictl exec -it <etcd-container-id> sh
```

![etcdctl 컨테이너 확인](/assets/img/post/kubernetes/etcdctl%20컨테이너%20확인.png)

* * *

- etcd 환경 변수 설정합니다.

```bash
$ export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
$ export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
$ export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
```

* * *

- ETCD 백업 실행합니다.

```bash
$ export ETCDCTL_API=3

$ etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/lib/etcds/etcd-backup-1309.db

$ exit
```

![etcd 백업 실행](/assets/img/post/kubernetes/etcd%20백업%20실행.png)

* * *

- ETCD 백업 파일을 확인합니다.

```bash
$ cd /var/lib/etcds
$ ls -al
```

![백업확인](/assets/img/post/kubernetes/백업%20확인.png)

* * *

### 2.3 Master Node 업그레이드 하기 :
- Crio를 먼저 설치합니다.

```bash
$ rpm -Uvh cri-o-1.31.13-*.rpm cri-tools-1.31.1-*.rpm kubernetes-cni-1.5.1-*.rpm
```

![Crio 업그레이드 진행](/assets/img/post/kubernetes/Crio%20업그레이드%20진행.png)

* * *

- Crio.conf 파일에서 pause 이미지 경로를 지정합니다.

```bash
$ vi /etc/crio/crio.conf.d/10-crio.conf

================================
[crio.image]
signature_policy = "/etc/crio/policy.json"
pause_image="harbor.test.com/kubernetes-install/pause:3.10" <- 추가

=================================

$ systemctl restart crio
```

* * *

- kubeadm만 설치합니다.

```bash
$ rpm -Uvh kubeadm-1.31.14-*.rpm
```

![Kubeadm 업그레이드 진행](/assets/img/post/kubernetes/Kubeadm%20업그레이드%20진행.png)

* * *

- 업그레이드 가능여부에 대해 확인합니다.

```bash
$ kubeadm upgrade plan
```

![업그레이드 확인](/assets/img/post/kubernetes/업그레이드%20확인.png)

> 마스터 노드가 여러개일 경우 일부만 업그레이드된 상태에서는 버전 불일치 경고가 발생하며, 이는 정상적인 과정이며 업그레이드 진행하시면됩니다.
{: .prompt-warning}

![마스터 노드 업그레이드 시 불일치 경고](/assets/img/post/kubernetes/마스터%20노드%20업그레이드%20시%20불일치%20경고.png)

* * *

- 마스터 노드 업그레이드합니다.

```bash
$ kubeadm upgrade apply v{KUBERNETES_VERSION}
```

![마스터 노드 업그레이드](/assets/img/post/kubernetes/마스터%20노드%20업그레이드.png)

* * *

- kubelet, kubectl RPM 설치 후 kubelet 재시작합니다.

```bash
$ rpm -Uvh kubelet-1.31.14-*.rpm kubectl-1.31.14-*.rpm
$ systemctl daemon-reload
$ systemctl restart kubelet
```

![kubelet, kubectl 업그레이드](/assets/img/post/kubernetes/kubelet,%20kubectl%20업그레이드.png)
![kubelet, kubectl 업그레이드 후 노드 버전 확인](/assets/img/post/kubernetes/kubelet,%20kubectl%20업그레이드%20후%20노드%20버전%20확인.png)

* * *

### 2.4 Worker Node 업그레이드 하기 :
- Crio를 먼저 설치합니다.

```bash
$ rpm -Uvh cri-o-1.31.13-*.rpm cri-tools-1.31.1-*.rpm kubernetes-cni-1.5.1-*.rpm
```

![Crio 업그레이드 진행](/assets/img/post/kubernetes/Crio%20업그레이드%20진행.png)

* * *

- Crio.conf 파일에서 pause 이미지 경로를 지정합니다.

```bash
$ vi /etc/crio/crio.conf.d/10-crio.conf

================================
[crio.image]
signature_policy = "/etc/crio/policy.json"
pause_image="harbor.test.com/library/kubernetes-install/pause:3.10" <- 추가

=================================

$ systemctl restart crio
```

* * *

- kubeadm만 설치합니다.

```bash
$ rpm -Uvh kubeadm-1.31.14-*.rpm
```

![워커노드 Kubeadm 업그레이드 진행](/assets/img/post/kubernetes/워커노드%20Kubeadm%20업그레이드%20진행.png)

* * *

- 노드 업그레이드를 적용합니다.

```bash
$ kubeadm upgrade node
```

![워커 노드 업그레이드](/assets/img/post/kubernetes/워커%20노드%20업그레이드.png)

* * *

- kubelet, kubectl RPM 설치 후 kubelet 재시작합니다.

```bash
$ rpm -Uvh kubelet-1.31.14-*.rpm kubectl-1.31.14-*.rpm
$ systemctl daemon-reload
$ systemctl restart kubelet
```

![워커노드 kubelet, kubectl 업그레이드](/assets/img/post/kubernetes/워커노드%20kubelet,%20kubectl%20업그레이드.png)
![워커노드 kubelet, kubectl 업그레이드 후 노드 버전 확인](/assets/img/post/kubernetes/워커노드%20kubelet,%20kubectl%20업그레이드%20후%20노드%20버전%20확인.png)

* * *