# dwdc signet

A public Bitcoin test chain, run by dwdc, with a faucet beside it. This
README is the place to look up its current settings. **When the chain
is reset, its challenge and faucet key change, and this file changes
with them.**

| Chain | Node | Consensus | Block time | Faucet |
|---|---|---|---|---|
| **BTC** | `btc.signet.dwdc.club:38333` | plain Bitcoin | 60 s | open, 1 sBTC a week per key |

**The coins are worthless and the chain will be reset.** Uptime is not
guaranteed. Don't build anything on it you would mind losing.

Last checked: 2026-12-15.

---

## BTC: Bitcoin Core signet

The BTC chain follows plain Bitcoin consensus, with one-minute blocks.

| | |
|---|---|
| Current chain | started **2026-12-14** |
| Node software | Bitcoin Core 31.1 with `-signetblocktime` (`bitcoin-core 31.1-1+dwdc4`) |
| Faucet | `nostr-faucet` 0.1.2 on `wss://relay.dwdc.club` |

### 1. Get a patched Bitcoin Core

Stock Bitcoin Core **cannot stay on this chain**. Core's signet has a
fixed ten-minute target with difficulty retargeting, so on a chain mined
every minute it raises the difficulty every 2016 blocks.

The fix is benthecarman's `-signetblocktime` patch. It was offered to
Core as [PR #27446](https://github.com/bitcoin/bitcoin/pull/27446) and
closed unmerged in January 2024. Bitcoin Knots carries it. Mutinynet
uses the same approach for its 30-second blocks.

You can get it from our APT repository (Ubuntu 26.04, `resolute`):

```sh
sudo curl -fsSL https://apt.dwdc.club/dwdc-apt-repo.gpg \
  -o /usr/share/keyrings/dwdc-apt.gpg
echo "deb [signed-by=/usr/share/keyrings/dwdc-apt.gpg] https://apt.dwdc.club resolute alfa" \
  | sudo tee /etc/apt/sources.list.d/dwdc.list
sudo apt update && sudo apt install bitcoin-core
```

Or you can build
[`DarkWebDivingClub/bitcoin-core`](https://github.com/DarkWebDivingClub/bitcoin-core),
branch `dwdc/signet-blocktime`. That is v31.1 plus the patch. It also
adds `--block-interval` to `contrib/signet/miner`, which you only need
if you mine.

### 2. Configure

```ini
signet=1
[signet]
signetchallenge=5121027a3cc443e2871a608fd4b18d4edc7263d8831ff38156df0d5669eb2d51261d0a2103da5709c1f4a50498e09d6cde139671b1f4f881d0a4b9025f9cf6bcb4417578e652ae
signetblocktime=60
addnode=btc.signet.dwdc.club:38333
```

**Copy both values exactly, don't retype them. Both are part of
consensus:**

- A wrong `signetchallenge` puts you on a private network of your own
  with no peers, so you will notice at once.
- A wrong `signetblocktime` puts you on **this** network but
  disagreeing about difficulty. You won't notice until your node forks
  off.

The chain is small (under 1 MB on 2026-12-15). A fresh node syncs from
`btc.signet.dwdc.club` within minutes.

| | |
|---|---|
| Genesis | standard signet genesis, height 0 |
| Headers | 80 bytes, SHA256d proof of work |
| Difficulty | held at the minimum |
| Challenge | 1-of-2 bare multisig |

### 3. Get coins

The faucet takes requests over Nostr. Any key may ask for **1 sBTC per
7 days**. The faucet also caps its total payout at 100 sBTC a day,
across all keys.

| | |
|---|---|
| Relay | `wss://relay.dwdc.club` |
| Faucet key | `npub1u07nv0vaagx26aw7dkta6n6xaazs69prrsm0q0998a3elhrqhtaqzuzn0c` |
| Faucet key (hex) | `e3fd363d9dea0cad75de6d97dd4f46ef450d14231c36f03ca53f639fdc60bafa` |
| Method | NWC `pay_onchain` |

The client asks your node for a new address, sends that address to the
faucet, and waits until the payment confirms. To use it:

1. **Install the client.** This needs Rust:

   ```sh
   cargo install --locked --git https://github.com/DarkWebDivingClub/nostr-faucet \
     --bin nostr-faucet-client
   ```

2. **Prepare your node.** It must be synced, its RPC must accept
   `rpcuser`/`rpcpassword` (the client does not support cookie
   authentication), and it must have a wallet for the coins to go to:

   ```sh
   bitcoin-cli -signet createwallet faucet
   ```

3. **Write `faucet-client.toml`.** `secret_key` is **your** Nostr key.
   Any nsec works, or make one with `openssl rand -hex 32`. Keep it:
   the quota is counted per key.

   ```toml
   [faucet]
   relay = "wss://relay.dwdc.club"
   pubkey = "npub1u07nv0vaagx26aw7dkta6n6xaazs69prrsm0q0998a3elhrqhtaqzuzn0c"
   secret_key = "<your key>"

   [bitcoind]
   rpc_host = "127.0.0.1"
   rpc_port = 38332
   rpc_user = "<rpcuser>"
   rpc_password = "<rpcpassword>"
   wallet = "faucet"
   chain_label = "btc.signet"
   ```

4. **Ask:**

   ```sh
   nostr-faucet-client faucet-client.toml 1      # amount in sBTC; 1 is the default
   ```

   ```
   paid 1 to tb1q…
   txid 8593750c…710a
   confirmed (1)
   ```

   This takes about a minute, the time to the next block. If you don't
   want to wait for the confirmation, set `NO_WAIT=1`.

The faucet's refusals say why. If you have already used your quota, the
answer is `QuotaExceeded`, together with when you may ask again. If you
get no answer at all, the faucet is down, not refusing you.

### Reset history

| Chain | Ran | Ended at height |
|---|---|---|
| current | 2026-12-14 onward | |
| previous | until 2026-12-14 | 148,379 |

The previous chain had a different challenge and a different faucet key.
Coins and wallets from it are gone. Your node won't even load a wallet
from the old chain: Bitcoin Core stamps the network into the wallet file
and refuses it on another signet with "Data is not in recognized
format". Make a new wallet.

---

## Lightning

[`dln-node`](https://github.com/DarkWebDivingClub/dln-node) is a
Lightning node controlled over Nostr. It runs on signet: point it at
your node from step 2 and fund it from the faucet.

There is no package for it yet. It builds from public source with a
stock Rust toolchain:

```sh
git clone https://github.com/DarkWebDivingClub/dln-node
cd dln-node
cargo build --release
```

Its README covers the config. The node holds its own keys, in
`keys_seed` in its data directory: back that file up.

## How the faucet works

[`nostr-faucet`](https://github.com/DarkWebDivingClub/nostr-faucet)
holds the source and the details. In short: the faucet runs next to
the chain's miner. It connects out to the relay and listens on no
port. Who may ask, and how much, is set by grants: Nostr events of
kind 30198 that the faucet's owner publishes.
