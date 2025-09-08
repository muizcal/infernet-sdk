# Infernet SDK

The Infernet SDK is a set of smart contracts from Ritual that enable on-chain smart contracts to subscribe to off-chain compute workloads.

Developers can inherit one of two simple interfaces, `CallbackConsumer` or `SubscriptionConsumer` in their smart contracts, and consume one-time or recurring computation.

> [!IMPORTANT]  
> Smart contract architecture, quick-start guides, and in-depth documentation can be found on the [Ritual documentation website](https://docs.ritual.net/infernet/sdk/introduction)

> [!WARNING]  
> These smart contracts are provided as-is. No guarantee, representation, or warranty is made regarding safety or correctness.

---

## Local deployment and usage

Ensure you have Foundry installed locally:

```bash
curl -L https://foundry.paradigm.xyz | bash
```
## Example Configuration (Annotated)

Below is an example configuration showing key fields. Do not include real private keys — use environment variables instead.
```json
{
  "rpc_url": "https://YOUR_RPC_PROVIDER.example",
  "chain_id": 1,
  "registry_contract": "0x0000000000000000000000000000000000000000",
  "wallet_private_key_env": "INFERNET_SDK_WALLET_PRIVATE_KEY",
  "models_path": "/models",
  "logging": { "level": "info", "file": null },
  "node": { "bind_address": "0.0.0.0", "port": 8080 },
  "docker": { "use_docker_socket": true }
}
```
## Field explanations:

- rpc_url — Ethereum-compatible RPC endpoint (Infura, Alchemy, or your node).

- chain_id — Numeric chain ID (1=mainnet, 5=Goerli, etc.).

- registry_contract — Ritual registry contract address.

- wallet_private_key_env — Name of environment variable holding private key.

- models_path — Path to ML models used by the SDK.

- logging.level — Logging level (info, debug, or error).

- node.bind_address/node.port — HTTP server address and port.

- docker.use_docker_socket — true uses Docker socket (set false in containerd or alternative environments).

## Troubleshooting

###  1. JSON Configuration Errors

**Symptom:** SDK fails to start or crashes with JSON parsing error.
**Fix:**
```bash
python -m json.tool config.json
# or
jq . config.json
```
- Ensure required fields are present (rpc_url, wallet_private_key_env, registry_contract, etc.).

- Use environment variables for secrets; never hardcode private keys.

###  2. RPC / Contract Call Failures

**Symptom:** Runtime error like:
```bash
eth_abi.exceptions.InsufficientDataBytes: Tried to read 32 bytes, only got 0 bytes.
```
**Cause:** Node could not retrieve data from the chain (empty/invalid contract response).
**Fix:**

- Check that rpc_url points to a valid endpoint.

- Verify the contract address and ABI match your network.

- Ensure chain_id matches your network.


###  3. Docker / Foundry / GPU Issues

**Symptom:** Containers or builds fail.
**Fix:**
- Docker Engine 24+ and Docker Compose v2+ recommended.

- For GPU builds, ensure drivers match Docker image CUDA version.

- Run docker system prune if image conflicts occur.

### 4. Kubernetes / containerd

**Symptom:** SDK expects /var/run/docker.sock and fails in containerd-only clusters.
**Cause:** Docker socket is required for current builds.
Workaround: Use Docker runtime or follow cloud deployment guides. 

### Using within your own contracts
```bash
To import Infernet as a library:
forge install https://github.com/ritual-net/infernet-sdk
```
To integrate with the contracts, import the available interfaces from ./src/consumer:
```bash
import {CallbackConsumer} from "infernet/consumer/Callback.sol";
import {SubscriptionConsumer} from "infernet/consumer/Subscription.sol";
```
Example usage:
```bash
contract MyContract is CallbackConsumer {
    function requestSomeComputeResponse() {
        _requestCompute(...);
    }

    function _receiveCompute(...) internal override {
        // Receive off-chain compute response
    }
}

contract MyContract2 is SubscriptionConsumer {
    function scheduleComputeResponse() {
        _createComputeSubscription(...);
    }

    function cancelScheduledComputeResponse() {
        _cancelComputeSubscription(...);
    }

    function _receiveCompute(...) internal override {
        // Receive recurring compute output
    }
}
```
## Deploying contracts on EVM networks

### 1 Copy .env.sample to .env and fill in your values:
```bash
cp .env.sample .env
```
### 2 Edit .env:
```bash
PRIVATE_KEY=your_private_key_here
RPC_URL=your_rpc_url_here
```
### 3 Build the contracts:
```bash
make build

```
### 4 Deploy the contracts:
```bash
make deploy

```
Ensure your account has sufficient balance for gas fees.

**License**
BSD 3-clause Clear