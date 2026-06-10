# Deploy an NFT on Seismic Testnet

A complete, beginner-friendly guide to building and deploying your own ERC-721 NFT contract on **Seismic Testnet** from an Ubuntu VPS. By the end you'll have a working open-mint NFT that anyone can claim with just gas fees.

This guide assumes you've never deployed a contract before. If you're already familiar with Foundry, you can skim — Seismic Foundry (`sforge`, `scast`) is a fork with the same UX.

---

## What you'll build

An open-mint NFT where:
- Anyone can mint, for free (just gas)
- Every NFT shares the same image and metadata (the simplest variant)
- Each token is a standard ERC-721, visible in MetaMask and any compatible wallet
- Metadata is hosted on IPFS for permanence

You can adapt this pattern for limited supply, allowlists, paid mints, or score-gated drops later.

---

## Network info

| | |
|---|---|
| Chain name | Seismic Testnet |
| Chain ID | `5124` |
| RPC URL | `https://testnet-1.seismictest.net/rpc` |
| Faucet | <https://faucet.seismictest.net/> |
| Explorer | <https://seismic-testnet.socialscan.io/> |
| Native currency | ETH (test, no real value) |

---

## Prerequisites

### Hardware

- Ubuntu **22.04 or 24.04** VPS
- **Minimum 2 GB RAM** (4 GB recommended — the Rust toolchain compilation needs it)
- 5 GB free disk space
- Root or sudo access

### Software

- An EVM wallet (MetaMask, Rabby, Frame, etc.) — used only for getting the private key of a fresh test account
- A Pinata account for IPFS uploads (free tier is enough): <https://pinata.cloud>

> ⚠️ **Always use a fresh, dedicated wallet for testnet deployments.** Never expose a private key that controls real funds.

---

## Step 1 — Prepare the NFT image

Create or pick the image your NFT will display. Recommendations:

- Format: **PNG or JPG**
- Resolution: around **800×800** to **2000×2000** pixels
- File size: under 5 MB

You can use a screenshot, AI-generated art, pixel art, a logo — anything visual that represents your project.

## Step 2 — Upload the image to IPFS

IPFS gives your file a permanent content-addressed URL that doesn't change even if you re-upload. We'll use Pinata as the gateway.

1. Go to <https://pinata.cloud> and sign up (free)
2. Verify your email
3. In the dashboard, click **Files** → **+ Add Files**
4. Upload your image
5. Click the uploaded file to see its **CID** (Content Identifier) — something like `bafkrei...` or `Qm...`
6. **Copy and save this CID.** This is your **image CID**.

## Step 3 — Create the metadata file

NFT metadata is a small JSON file that tells wallets and marketplaces what your NFT looks like. Create a file called `metadata.json` with this content (replace the image CID with your own):

```json
{
  "name": "Your NFT Name",
  "description": "A short description of what this NFT represents.",
  "image": "ipfs://YOUR_IMAGE_CID_HERE",
  "external_url": "https://your-project-site.com",
  "attributes": [
    {"trait_type": "Network", "value": "Seismic Testnet"},
    {"trait_type": "Edition", "value": "Genesis"}
  ]
}
```

Save this file locally.

## Step 4 — Upload metadata to IPFS

Repeat the Pinata upload, but this time with `metadata.json`:

1. Pinata → **Files** → **+ Add Files** → select `metadata.json`
2. Copy its **CID** after upload
3. **Save this CID.** This is your **metadata CID** — it's the one that goes inside the contract.

Now you have two CIDs:
- Image CID (already inside the metadata file)
- Metadata CID (goes into the contract in step 11)

---

## Step 5 — SSH into your VPS

```bash
ssh root@your-vps-ip
```

## Step 6 — Install system dependencies

```bash
sudo apt update
sudo apt install -y curl git build-essential pkg-config libssl-dev jq tmux
```

If your VPS has less than 2 GB of RAM, add swap to prevent out-of-memory during the build:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## Step 7 — Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Choose `1) Proceed with standard installation`. Then activate it:

```bash
source "$HOME/.cargo/env"
rustc --version
```

You should see a version string like `rustc 1.81.0 (...)`.

## Step 8 — Install Seismic Foundry

Two commands — first the manager, then the actual tools:

```bash
curl -L \
  -H "Accept: application/vnd.github.v3.raw" \
  "https://api.github.com/repos/SeismicSystems/seismic-foundry/contents/sfoundryup/install?ref=seismic" | bash

source ~/.bashrc
```

Run the toolchain installer inside tmux so a dropped SSH session doesn't kill it:

```bash
tmux new -s build
sfoundryup
```

⏱ Expect 5 to 20 minutes — the Rust compilation is the slow part. Detach with `Ctrl+B` then `D`, reattach with `tmux attach -t build`.

When it finishes, verify:

```bash
sforge --version
scast --version
```

If `sforge` isn't found:

```bash
export PATH="$HOME/.seismic/bin:$PATH"
echo 'export PATH="$HOME/.seismic/bin:$PATH"' >> ~/.bashrc
```

## Step 9 — Initialize the project

```bash
cd ~
sforge init my-nft --no-git
cd my-nft
rm -f src/Counter.sol test/Counter.t.sol script/Counter.s.sol
```

You should now have empty `src/`, `script/`, and `test/` directories ready for your contract.

## Step 10 — Write the NFT contract

Paste this entire block into the terminal. It creates `src/MyNFT.sol`:

```bash
cat > src/MyNFT.sol << 'EOF'
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

contract MyNFT {
    string public name = "Your NFT Name";
    string public symbol = "YNFT";
    string public constant _tokenURI = "ipfs://YOUR_METADATA_CID";

    uint256 public totalSupply;
    mapping(uint256 => address) public ownerOf;
    mapping(address => uint256) public balanceOf;
    mapping(uint256 => address) public getApproved;
    mapping(address => mapping(address => bool)) public isApprovedForAll;

    event Transfer(address indexed from, address indexed to, uint256 indexed tokenId);
    event Approval(address indexed owner, address indexed approved, uint256 indexed tokenId);
    event ApprovalForAll(address indexed owner, address indexed operator, bool approved);
    event Minted(address indexed minter, uint256 indexed tokenId);

    function mint() external returns (uint256 tokenId) {
        tokenId = totalSupply + 1;
        totalSupply = tokenId;
        ownerOf[tokenId] = msg.sender;
        balanceOf[msg.sender] += 1;
        emit Transfer(address(0), msg.sender, tokenId);
        emit Minted(msg.sender, tokenId);
    }

    function mintBatch(uint256 count) external {
        require(count > 0 && count <= 10, "1..10");
        for (uint256 i = 0; i < count; i++) {
            uint256 tokenId = totalSupply + 1;
            totalSupply = tokenId;
            ownerOf[tokenId] = msg.sender;
            balanceOf[msg.sender] += 1;
            emit Transfer(address(0), msg.sender, tokenId);
            emit Minted(msg.sender, tokenId);
        }
    }

    function tokenURI(uint256 tokenId) external view returns (string memory) {
        require(ownerOf[tokenId] != address(0), "Nonexistent");
        return _tokenURI;
    }

    function approve(address to, uint256 tokenId) external {
        address owner = ownerOf[tokenId];
        require(owner == msg.sender || isApprovedForAll[owner][msg.sender], "Not authorized");
        getApproved[tokenId] = to;
        emit Approval(owner, to, tokenId);
    }

    function setApprovalForAll(address operator, bool approved) external {
        isApprovedForAll[msg.sender][operator] = approved;
        emit ApprovalForAll(msg.sender, operator, approved);
    }

    function transferFrom(address from, address to, uint256 tokenId) public {
        require(ownerOf[tokenId] == from, "Wrong owner");
        require(to != address(0), "Zero address");
        require(
            msg.sender == from ||
            getApproved[tokenId] == msg.sender ||
            isApprovedForAll[from][msg.sender],
            "Not authorized"
        );
        delete getApproved[tokenId];
        balanceOf[from] -= 1;
        balanceOf[to] += 1;
        ownerOf[tokenId] = to;
        emit Transfer(from, to, tokenId);
    }

    function safeTransferFrom(address from, address to, uint256 tokenId) external {
        transferFrom(from, to, tokenId);
    }

    function safeTransferFrom(address from, address to, uint256 tokenId, bytes calldata) external {
        transferFrom(from, to, tokenId);
    }

    function supportsInterface(bytes4 id) external pure returns (bool) {
        return id == 0x80ac58cd || id == 0x5b5e139f || id == 0x01ffc9a7;
    }
}
EOF
```

### What this contract does

- **`mint()`** — Anyone can call this. Mints one NFT to the caller. Free (just gas).
- **`mintBatch(count)`** — Mint between 1 and 10 NFTs in one transaction. Saves gas.
- **`tokenURI(tokenId)`** — Returns the IPFS metadata URL. All tokens share the same URI in this simplest version.
- **Standard ERC-721** — `transferFrom`, `approve`, `setApprovalForAll`, etc. Works with any wallet or marketplace that supports ERC-721.
- **No OpenZeppelin dependency** — Keeps the contract small and compatible with the pre-release `ssolc` compiler.

## Step 11 — Insert your metadata CID

Replace the placeholder with your actual metadata CID:

```bash
sed -i 's|YOUR_METADATA_CID|bafkreif5qw6kfz6vwbqpkfrnttn4k6d6a5d6mptqraredfqq46vn6g4gqi|' src/MyNFT.sol
```

(Use your own CID from step 4, not the example one.)

Verify:

```bash
grep "_tokenURI" src/MyNFT.sol
```

You should see the line with your CID in place.

## Step 12 — Write the deploy script

```bash
cat > script/Deploy.s.sol << 'EOF'
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

import "forge-std/Script.sol";
import "../src/MyNFT.sol";

contract Deploy is Script {
    function run() external {
        uint256 pk = vm.envUint("PRIVATE_KEY");
        vm.startBroadcast(pk);
        MyNFT nft = new MyNFT();
        console.log("NFT deployed to:", address(nft));
        console.log("Deployer:", vm.addr(pk));
        vm.stopBroadcast();
    }
}
EOF
```

## Step 13 — Build

```bash
sforge build
```

You should see `Compiler run successful` (with a pre-release warning — that's normal for `ssolc`).

## Step 14 — Get test ETH

In MetaMask:

1. Create a **fresh account** (account icon → Add account → Add a new account)
2. Copy its address
3. Go to <https://faucet.seismictest.net/>, paste the address, and request
4. Wait ~30 seconds for confirmation

Then get that account's private key:

- MetaMask → the new account → three dots → **Account details** → **Show private key**

> 💡 MetaMask returns the key as 64 hex chars **without** `0x`. You'll add the `0x` prefix yourself in the next step.

## Step 15 — Set the private key

Leading space prevents bash from logging it to history:

```bash
 export PRIVATE_KEY=0xYOUR_64_HEX_CHARS_FROM_METAMASK
```

Verify:

```bash
echo ${PRIVATE_KEY:0:4}    # must print 0x..
```

## Step 16 — Deploy

```bash
sforge script script/Deploy.s.sol:Deploy \
  --rpc-url https://testnet-1.seismictest.net/rpc \
  --private-key $PRIVATE_KEY \
  --broadcast \
  -vvv
```

You'll see output like:

```
== Logs ==
  NFT deployed to: 0xABCDEF1234...
  Deployer: 0xYourAddress...

✅  [Success] Hash: 0x...
Contract Address: 0xABCDEF1234...
ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

**Save the contract address.** This is your NFT contract.

## Step 17 — Verify the contract works

Check that the basics respond:

```bash
# Should print the name
scast call 0xYOUR_NFT_CONTRACT "name()(string)" \
  --rpc-url https://testnet-1.seismictest.net/rpc

# Should print 0 (no one has minted yet)
scast call 0xYOUR_NFT_CONTRACT "totalSupply()(uint256)" \
  --rpc-url https://testnet-1.seismictest.net/rpc
```

## Step 18 — Mint your first NFT

> ⚠️ **Important about gas**: Seismic testnet sometimes underestimates gas during automatic estimation, causing transactions to silently revert. Always pass `--gas-limit` and `--gas-price` explicitly on your first mints.

```bash
scast send 0xYOUR_NFT_CONTRACT "mint()" \
  --rpc-url https://testnet-1.seismictest.net/rpc \
  --private-key $PRIVATE_KEY \
  --gas-limit 300000 \
  --gas-price 1000000000
```

Success looks like a JSON response with `"status": "0x1"` and two events: `Transfer` (from address 0 to your address) and `Minted`.

Check that totalSupply is now 1:

```bash
scast call 0xYOUR_NFT_CONTRACT "totalSupply()(uint256)" \
  --rpc-url https://testnet-1.seismictest.net/rpc
```

And check that you own token #1:

```bash
scast call 0xYOUR_NFT_CONTRACT "ownerOf(uint256)(address)" 1 \
  --rpc-url https://testnet-1.seismictest.net/rpc
```

## Step 19 — See your NFT on the explorer

```
https://seismic-testnet.socialscan.io/address/0xYOUR_NFT_CONTRACT
```

You should see the deployment transaction and your first mint.

To view it inside MetaMask:

1. MetaMask → **NFTs** tab
2. **Import NFT**
3. Contract address: your NFT contract
4. Token ID: `1`
5. Import — your NFT should appear with its image

(MetaMask sometimes takes a minute to fetch IPFS metadata. If the image doesn't show, wait and refresh.)

---

## Common gotchas

| Problem | Fix |
|---|---|
| `replacement transaction underpriced` | A previous transaction is pending. Wait, or use a fresh wallet, or pass higher `--gas-price` |
| `mint()` returns `status: 0x0` (silent revert) | Auto gas estimation is broken on testnet. Pass `--gas-limit 300000 --gas-price 1000000000` explicitly |
| `vm.envUint: missing hex prefix` | `PRIVATE_KEY` doesn't start with `0x`. Re-export with the prefix |
| `insufficient funds` | Hit the faucet for your deployer wallet |
| Image doesn't show in MetaMask | IPFS gateway is slow. Wait a few minutes, or check your metadata JSON points to a real image CID |
| `Compiler run successful with warnings` | The pre-release warning is harmless. Deployment will work |

---

## How to adapt the contract

**Limited supply**: Add a `MAX_SUPPLY` constant and require it inside `mint`:

```solidity
uint256 public constant MAX_SUPPLY = 1000;

function mint() external {
    require(totalSupply < MAX_SUPPLY, "Sold out");
    // ... rest of mint
}
```

**Per-wallet limit**: Track mints per address:

```solidity
mapping(address => uint256) public minted;
uint256 public constant MAX_PER_WALLET = 3;

function mint() external {
    require(minted[msg.sender] < MAX_PER_WALLET, "Limit reached");
    minted[msg.sender]++;
    // ... rest of mint
}
```

**Paid mint**: Require value sent with the transaction:

```solidity
uint256 public constant MINT_PRICE = 0.001 ether;

function mint() external payable {
    require(msg.value >= MINT_PRICE, "Not enough ETH");
    // ... rest of mint
}
```

**Unique metadata per token**: Replace `_tokenURI` constant with per-token storage. Each token's URI becomes a separate IPFS file (`metadata/1.json`, `metadata/2.json`, ...).

---

## Frontend integration

Once deployed, you can let users mint from a web app. Two options:

### Option A — Raw `window.ethereum`

Calls `mint()` as a normal transaction. Works in any browser with MetaMask:

```javascript
const txHash = await window.ethereum.request({
  method: 'eth_sendTransaction',
  params: [{
    from: userAddress,
    to: '0xYOUR_NFT_CONTRACT',
    data: '0x1249c58b',  // function selector for mint()
    gas: '0x493e0',      // 300,000 gas (matches the CLI gas-limit)
  }],
});
```

### Option B — viem or ethers

For ABI-aware calls (cleaner code, easier error handling):

```javascript
import { createWalletClient, custom, parseAbi } from 'viem';

const wallet = createWalletClient({
  transport: custom(window.ethereum),
});

const txHash = await wallet.writeContract({
  address: '0xYOUR_NFT_CONTRACT',
  abi: parseAbi(['function mint() returns (uint256)']),
  functionName: 'mint',
});
```

---

## Where to go next

- **Read the Seismic docs**: <https://docs.seismic.systems/>
- **Browse example apps**: <https://github.com/SeismicSystems/seismic-starter>
- **Add a marketplace listing**: NFTs on Seismic are standard ERC-721, so any explorer with NFT support will display them once viewing tooling matures
- **Explore shielded NFTs**: Use Seismic's `saddress` to hide token ownership on-chain — a unique feature you can't replicate on other EVM chains

---

## TL;DR

```
upload image → upload metadata → install sforge → write contract →
sforge build → fund wallet → export PRIVATE_KEY=0x... →
sforge script → mint with --gas-limit 300000 --gas-price 1000000000 → done
```

MIT licensed. Adapt freely.
