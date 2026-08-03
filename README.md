#  Chaindata Snapshot

Snapshot at block **328361**

## Quick Start
```bash
apt update && apt install -y zstd
```

```bash
wget https://github.com/CypherTroopers/tarlatest/releases/download/328361/chaindata0-328361.tar.zst \
&& wget https://github.com/CypherTroopers/tarlatest/releases/download/328361/chaindata0-328361.tar.zst.sha256 \
&& sha256sum -c chaindata0-328361.tar.zst.sha256 \
&& tar -I zstd -xvf chaindata0-328361.tar.zst
```
