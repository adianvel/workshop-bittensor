# Workshop Bittensor - Co-Learning Camp

Repository ini berisi hasil pembelajaran dari **Bittensor Co-Learning Camp** oleh ETH JKT. Proyek ini mengimplementasikan subnet node menggunakan Bittensor Subnet Template.

## Tentang Bittensor

[Bittensor](https://bittensor.com/) adalah jaringan blockchain terdesentralisasi yang menginsentifkan pembuatan kecerdasan buatan melalui mekanisme **subnet**. Setiap subnet terdiri dari:

- **Miners** — Node yang menghasilkan value (menjawab query)
- **Validators** — Node yang mengevaluasi respons miner dan menentukan distribusi reward melalui [Yuma Consensus](https://bittensor.com/documentation/validating/yuma-consensus)

## Struktur Proyek

```
workshop-bittensor/
├── bittensor-subnet-template/   # Template subnet Bittensor
│   ├── neurons/
│   │   ├── miner.py             # Entry point miner
│   │   └── validator.py         # Entry point validator
│   ├── template/
│   │   ├── protocol.py          # Definisi protokol Synapse
│   │   ├── base/                # Base classes (miner, validator, neuron)
│   │   └── validator/           # Logic reward & forward pass
│   ├── tests/                   # Unit tests
│   └── requirements.txt         # Dependencies
└── wallet/                      # Wallet configuration
```

## Prasyarat

- Python 3.9+
- Git
- RAM: 8 GB minimum
- Storage: 50 GB SSD
- Port 8091 terbuka di firewall

## Setup & Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/<username>/workshop-bittensor.git
cd workshop-bittensor
```

### 2. Buat Virtual Environment

```bash
python3 -m venv ~/bittensor-env
source ~/bittensor-env/bin/activate
```

### 3. Install btcli & Dependencies

```bash
pip install --upgrade pip
pip install bittensor-cli
cd bittensor-subnet-template
pip install -e .
```

### 4. Buat Wallet

```bash
btcli wallet create --wallet-name mywallet --hotkey miner1
```

> **Penting:** Simpan mnemonic phrase di tempat yang aman. Jangan pernah share atau upload ke cloud.

### 5. Register ke Subnet

```bash
# Via pembayaran TAO
btcli subnet register --netuid <NETUID> --wallet.name mywallet --wallet.hotkey miner1

# Via Proof-of-Work (gratis)
btcli subnet pow_register --netuid <NETUID> --wallet.name mywallet --wallet.hotkey miner1
```

### 6. Jalankan Miner

```bash
python neurons/miner.py \
  --netuid <NETUID> \
  --wallet.name mywallet \
  --wallet.hotkey miner1 \
  --axon.port 8091 \
  --logging.debug
```

### 7. Jalankan Validator

```bash
python neurons/validator.py \
  --netuid <NETUID> \
  --wallet.name mywallet \
  --wallet.hotkey miner1
```

## Perintah Berguna

```bash
# Cek versi btcli
btcli --version

# List wallet
btcli wallet list

# Cek saldo
btcli wallet balance --wallet-name mywallet

# List subnet yang tersedia
btcli subnets list

# Cek posisi di metagraph
btcli subnets metagraph --netuid <NETUID>
```

## Referensi

- [Panduan Setup Node - ETH JKT](https://docs.ethjkt.com/docs/Bittensor-Co-Learning-Camp/panduan-setup-node)
- [Bittensor Documentation](https://docs.bittensor.com/)
- [Bittensor Discord](https://discord.gg/bittensor)
- [Taostats - Network Explorer](https://taostats.io/)

## Lisensi

Proyek ini menggunakan lisensi [MIT](bittensor-subnet-template/LICENSE).
