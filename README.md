# SPARTA DSMC · RHEL 8.10 Podman

RHEL 8.10 x86_64에서 중성 아르곤 DSMC 계산을 오프라인으로 실행하는 CPU 배포본입니다. SPARTA, MPICH, Python을 포함합니다. 서버에는 일반 계정에서 실행 가능한 Podman이 필요합니다.

[최신 반입 파일과 시험 기록 받기](https://github.com/DaehyeonKyeong-berkeley/dsmc-podman-rhel8/releases/latest)

## 서버에서 첫 실행

릴리스의 `DSMC_RHEL8_PODMAN_TRANSFER.tar.gz`와 `SHA256SUMS`를 쓰기 가능한 빈 폴더에 복사한 뒤 Bash에서 실행하세요.

```bash
sha256sum -c SHA256SUMS &&
tar -xzf DSMC_RHEL8_PODMAN_TRANSFER.tar.gz &&
cd DSMC_RHEL8_PODMAN &&
sha256sum --quiet -c FILES.sha256 &&
bash load.sh &&
bash run.sh smoke 2
```

로그에 `on 2 procs for 10 steps`가 나오고 종료 코드가 0이면 계산이 완료된 것입니다. 이어서 `bash run.sh init`을 실행하면 호스트 폴더에 `work/pressure_channel/in.channel`이 생깁니다.

다른 입력으로 계산하는 방법과 결과 위치는 압축파일 안의 `START_KO.md`에서 확인하세요. 각 릴리스에는 시험 환경과 결과를 담은 `podman-preflight.json`과 콘솔 로그가 있습니다.

