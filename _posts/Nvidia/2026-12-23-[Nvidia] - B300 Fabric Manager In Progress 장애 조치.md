---
layout: post
title: " B300 Fabric Manager In Progress 장애 조치"
date: 2026-12-23
categories: [Nvidia]
tags: [Nvidia, Gpu]
image: /assets/img/post-title/nvidia-wallpaper.jpg
mermaid: true
---

## 1. 배경 :

> OpenStack GPU 패스스루 환경에서 k8s 워커 노드로 전환한 뒤, GPU Fabric 상태가 `In Progress`에서 넘어가지 않아 gpu-operator 구축 후 `cuda-validator`가 정상적으로 초기화가 안되는 이슈가 발생하여 조치한 내용이며, 장애 발생한 사진에 대해서는 고객사 환경상 반출이 불가하여 텍스트로 작성한 점 참고 부탁드립니다.
{: .prompt-warning}

---

## 1.1 구성 환경 :

| 항목 | 내용 |
|---|---|
| GPU | NVIDIA B300 × 8 (HGX, NVSwitch) |
| Fabric 구성 요소 | `nvidia-fabricmanager`, `nvlsm` (NVLink Subnet Manager) |
| 이전 용도 | OpenStack VM에 GPU를 1장씩 패스스루 (vfio-pci, Shared NVSwitch 모드) |
| 현재 용도 | Kubernetes 워커 노드 (Run:ai), GPU 8장을 베어메탈로 사용 |

---

## 2. 증상 :

- `nvidia-smi -q`로 확인하면 GPU 8장 모두 Fabric 상태가 `In Progress`에 머물러 있었습니다.

```bash
Fabric
    State       : In Progress
    Status      : N/A
    CliqueId    : N/A
```

- 하지만 Fabric Manager 서비스 자체는 정상으로 보였습니다.

```bash
● nvidia-fabricmanager.service - NVIDIA fabric manager service
   Active: active (running)
...
OpenSM[...]: Entering DISCOVERING state
OpenSM[...]: Entering MASTER state
nv-fabricmanager[...]: Successfully configured all the available GPUs. NVLink Peer-to-Peer support will be enabled ...
systemd[1]: Started NVIDIA fabric manager service.
```

> FM과 NVLSM은 성공을 보고하는데 GPU 쪽 Fabric 등록만 끝나지 않는 상태**였고, 재부팅 후 11시간이 지나도 그대로였습니다.
{: .prompt-warning}

---

## 3. 진단 과정 :
### 3.1 상태 판별: 초기화 중인가, 멈춘 것인가? :

- 정상이라면 FM이 시작되고 1~2분 안에 `Completed / Success`로 바뀌므로, 아래 명령으로 GPU 8장의 상태를 한 번에 집계해 변화를 지켜봤습니다.

```bash
$ watch -n 5 "nvidia-smi -q | grep -A2 -i 'fabric$' | grep -E 'State|Status' | sort | uniq -c"
```

> 몇 분이 지나도 `In Progress`가 그대로면 진행 중이 아니라 멈춘 상태로 판단합니다.
{: .prompt-warning}

---

### 3.2 FM / NVLSM 로그 확인하기 :

```bash
$ systemctl status nvidia-fabricmanager
$ journalctl -u nvidia-fabricmanager -b --no-pager | tail -50
$ grep -iE "ERR|error|fail" /var/log/nvlsm.log | tail -20
```

- `nvlsm.log`에는 **재시작 이전** 실행분의 에러가 남아 있었습니다.

```bash
sm_mad_ctrl_send_err_cb: ERR 3113: MAD completed in error (IB_TIMEOUT): SubnSet(...)
sm_mad_ctrl_send_err_cb: ERR 3120: Timeout while getting attribute 0x10 (NodeDescription)
v115_send_mad: ERR 3E03: MAD send failed (IB_UNKNOWN_ERROR)
******************** ERRORS DURING INITIALIZATION ********************
```

> 재시작 이후에는 `do_sweep: Entering heavy sweep ...` 같은 평상시 로그만 남고 새 에러는 없었으며, FM과 NVLSM은 정상이라는 뜻입니다.
{: .prompt-tip}

---

### 3.3 커널 로그: 드라이버가 반복해서 붙었다 떨어지는 증상 :

- NVIDIA 드라이버가 계속 초기화됐다 해제되고 있었고, Persistence 모드가 꺼져 있을 때 흔히 보이는 패턴입니다.

```bash
$ dmesg -T | grep -iE "xid|sxid|nvlink|fabric" | tail -30
```

```bash
nvidia-nvlink: Unregistered Nvlink Core, major device number 501
nvidia-nvlink: Nvlink Core is being initialized, major device number 501
nvidia-nvlink: Unregistered Nvlink Core, major device number 501
nvidia-nvlink: Nvlink Core is being initialized, major device number 501
... (약 1초 간격으로 반복)
```

---

## 4. 원인 분석 :
### 4.1 Persistence 데몬 기동 실패 :

```bash
$ systemctl status nvidia-persistenced --no-pager | head -5
$ nvidia-smi -q | grep -i "persistence mode" | sort | uniq -c
```

```bash
× nvidia-persistenced.service - NVIDIA Persistence Daemon
   Active: failed (Result: exit-code)
      8     Persistence Mode    : Disabled
```

- 실패 원인은 다음 로그에서 확인했습니다.

```bash
$ journalctl -u nvidia-persistenced -b --no-pager | tail -20
```

```bash
nvidia-persistenced[...]: Failed to query NVIDIA devices. Please ensure that the NVIDIA device files (/dev/nvidia*) exist ...
systemd[1]: nvidia-persistenced.service: Start request repeated too quickly.
systemd[1]: Failed to start NVIDIA Persistence Daemon.
```

- 부팅 과정에서 **NVIDIA 커널 모듈이 올라오기 전에 persistenced가 먼저 실행되어** `/dev/nvidia*`를 찾지 못하여 systemd가 재시도 한도를 넘기면서 서비스를 포기했고, 이후로 계속 꺼진 상태였습니다.

> persistenced를 정상화한 뒤 다시 확인했지만, Fabric 상태는 여전히 `In Progress`였습니다. **원인이 하나 더 있었습니다.**
{: .prompt-info}

---

### 4.2 Fabric Manager가 Shared NVSwitch 모드로 동작 :

```bash
$ grep -E "^FABRIC_MODE|^FM_" /usr/share/nvidia/nvswitch/fabricmanager.cfg
```

```bash
FABRIC_MODE=1
FABRIC_MODE_RESTART=0
FM_CMD_BIND_INTERFACE=127.0.0.1
FM_CMD_PORT_NUMBER=6666
...
```

- `FABRIC_MODE`의 값의 용도는 아래와 같습니다.

| 값 | 모드 | 용도 |
|---|---|---|
| `0` | Bare metal | 호스트(또는 k8s)가 GPU 전체를 직접 사용 |
| `1` | Shared NVSwitch | GPU를 파티션 단위로 VM에 패스스루 |
| `2` | vGPU | vGPU 멀티테넌시 |

> Shared NVSwitch 모드에서 FM은 NVSwitch만 설정하고, **파티션이 활성화되기 전까지 GPU를 Fabric에 붙이지 않습니다.** 
> 
> 그래서 FM 로그는 `Successfully configured`인데 GPU는 계속 `In Progress`로 남았던 것입니다.
>
> 이 서버는 원래 OpenStack VM에 GPU를 1장씩 할당하던 서버였고, 그때 설정한 값이 워커 노드로 전환한 뒤에도 그대로 남아 있었습니다.
{: .prompt-info}

---

### 4.3 OpenStack용 VFIO 설정 잔존 :

- OpenStack 패스스루용으로 넣어 둔 vfio-pci 설정도 남아 있었고, B300 GPU 8장을 vfio-pci가 점유하도록 되어 있었습니다.

```bash
$ cat /proc/cmdline
$ grep -rE "vfio|blacklist nvidia" /etc/modprobe.d/ /etc/modules-load.d/
$ lspci -nnk -d 10de: | grep "Kernel driver in use" | sort | uniq -c
```

---

## 5. 조치 내용 :

> ⚠️ 모든 작업은 GPU 워크로드가 없는 상태에서 진행합니다.
{: .prompt-warning}

---

### 5.1 NVIDIA Persistence 서비스 기동 순서 보장 :

**원인:** 부팅할 때 NVIDIA 드라이버보다 persistenced가 먼저 기동됨
**조치 1.** NVIDIA 커널 모듈이 부팅 초기에 로드되도록 설정 파일을 추가합니다.

```bash
$ cat <<'EOF' > /etc/modules-load.d/nvidia.conf
nvidia
nvidia_uvm
EOF

$ systemctl restart systemd-modules-load
$ lsmod | grep -E "^nvidia(_uvm)? "
```

**조치 2 (선택).** persistenced가 모듈 로드 이후에 뜨도록 순서를 지정합니다.

```bash
$ mkdir -p /etc/systemd/system/nvidia-persistenced.service.d
$ cat <<'EOF' > /etc/systemd/system/nvidia-persistenced.service.d/override.conf
[Unit]
After=systemd-modules-load.service
Wants=systemd-modules-load.service
EOF

$ systemctl daemon-reload
```

**조치 3.** 실패 상태를 초기화하고 서비스를 다시 기동합니다. NVSwitch 시스템에서는 **persistenced → Fabric Manager** 순서로 띄웁니다.

```bash
$ systemctl stop nvidia-fabricmanager
$ systemctl reset-failed nvidia-persistenced
$ systemctl start nvidia-persistenced
$ nvidia-smi -q | grep -i "persistence mode" | sort | uniq -c   # Enabled 8 확인
$ systemctl start nvidia-fabricmanager
```

---

### 5.2 기존 VFIO 설정 백업 및 제거 :

**원인:** OpenStack VM의 GPU 할당용 vfio-pci 설정이 B300 GPU 8장을 점유

**① 설정 파일 백업 후 제거**

```bash
$ mkdir -p /root/vfio-backup
$ mv /etc/modules-load.d/vfio.conf /root/vfio-backup/modules-load.d-vfio.conf
$ mv /etc/modprobe.d/vfio.conf     /root/vfio-backup/modprobe.d-vfio.conf
```

> `blacklist nvidia`가 들어간 파일이 있다면 같이 백업하고 제거합니다.
{: .prompt-warning}

---

**② 커널 파라미터에서 vfio 항목 제거** (`/proc/cmdline`에 있는 경우만)

```bash
$ grubby --update-kernel=ALL --remove-args="vfio-pci.ids=<값> rd.driver.pre=vfio-pci"
```

> `intel_iommu=on`, `iommu=pt`는 남아 있어도 대부분 문제없습니다.
{: .prompt-info}

---

**③ initramfs 재생성**

- initramfs 안에 vfio 설정이 남아 있으면, 설정 파일을 지워도 부팅 때 vfio가 GPU를 먼저 잡을 수 있습니다.

```bash
$ dracut -f --regenerate-all
```

---

**④ 재부팅 후 확인**

```bash
$ lspci -nnk -d 10de: | grep "Kernel driver in use" | sort | uniq -c   # 전부 nvidia
$ nvidia-smi -L                                                        # GPU 8장
```

---

### 5.3 Fabric Manager 동작 모드 변경 :

**원인:** OpenStack VM용 Shared NVSwitch 모드(`FABRIC_MODE=1`)가 남아 있음

```bash
# 현재 값 확인
$ grep -E "^FABRIC_MODE|^FM_" /usr/share/nvidia/nvswitch/fabricmanager.cfg

# 백업
$ cp /usr/share/nvidia/nvswitch/fabricmanager.cfg{,.bak.$(date +%F)}

# FABRIC_MODE=1 → 0
$ sed -i 's/^FABRIC_MODE=1/FABRIC_MODE=0/' /usr/share/nvidia/nvswitch/fabricmanager.cfg
$ grep ^FABRIC_MODE= /usr/share/nvidia/nvswitch/fabricmanager.cfg

# 재기동
$ systemctl restart nvidia-fabricmanager
```

- FM을 재시작해도 상태가 바뀌지 않으면 GPU를 리셋한 뒤 다시 띄우거나 재부팅합니다.

```bash
$ systemctl stop nvidia-fabricmanager
$ systemctl stop nvidia-persistenced
$ nvidia-smi -r
$ systemctl start nvidia-persistenced
$ systemctl start nvidia-fabricmanager
```

---

## 6. 결과 확인 :

- GPU 8장 모두 다음 상태가 되면 정상입니다.

```bash
$ sleep 60
$ nvidia-smi -q | grep -A2 -i "fabric$" | grep -E "State|Status" | sort | uniq -c
```

```bash
      8         State     : Completed
      8         Status    : Success
```

- 함께 확인할 항목은 다음과 같습니다.

```bash
$ systemctl is-active nvidia-persistenced nvidia-fabricmanager   # active / active
$ nvidia-smi -q | grep -i "persistence mode" | sort | uniq -c    # Enabled 8
$ nvidia-smi nvlink -s -i 0 | head                               # 링크 활성
```

---