# Chaindata Snapshot

Snapshot at block **328361**.

## Requirements

```bash
apt update && apt install -y zstd
```

## Download and Verify

```bash
wget https://github.com/CypherTroopers/tarlatest/releases/download/328361/chaindata0-328361.tar.zst \
&& wget https://github.com/CypherTroopers/tarlatest/releases/download/328361/chaindata0-328361.tar.zst.sha256 \
&& sha256sum -c chaindata0-328361.tar.zst.sha256
```

Expected output:

```text
chaindata0-328361.tar.zst: OK
```

## Extract

```bash
tar -I zstd -xvf chaindata0-328361.tar.zst
```

This archive contains the `chaindata` directory at block **328361**.
