# Chaindata Snapshot

Snapshot at block **393884**.

## Requirements

```bash
apt update && apt install -y zstd wget
```

## Download and Verify

```bash
wget https://github.com/CypherTroopers/tarlatest/releases/download/393884/chaindata0-393884.tar.zst \
&& wget https://github.com/CypherTroopers/tarlatest/releases/download/393884/chaindata0-393884.tar.zst.sha256 \
&& sha256sum -c chaindata0-393884.tar.zst.sha256
```

Expected output:

```text
chaindata0-393884.tar.zst: OK
```

## Extract

```bash
tar -I zstd -xvf chaindata0-393884.tar.zst
```

This archive contains the `chaindata` directory at block **393884**.
