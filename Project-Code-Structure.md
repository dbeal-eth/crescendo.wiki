Crescendo is currently stored as a monorepo containing source contracts, builder files, tests, deployment scripts, and a ugly looking web interface for demo purposes.

All code is in Typescript, and `typechain` is used for typechecking against the contract methods.

Here is a general project breakdown:

* `contracts`: contains all the smart contracts
* `contracts/strategies`: contains deployable contracts implementing the `Crescendo` abstract contract
* `contracts/Treasury.sol`: implementation of treasury required for Crescendo to maintain required buffer funds. The treasury controller should be set to the Crescendo contract with `setController` after the strategy is deployed.
* `scripts`: contains shell scripts and JS files needed for deployment and testing and misc
* `test`: includes typescript tests for smart contracts
* `web`: the demo/testing web interface

Additionally, the hardhat configuration includes a few convenience features:

* supplying the `INFURA` environment variable with a token will automatically enable mainnet forking from current mainnet block (omission is a private net only)
* supplying the `KEY` environment variable with a private key hex will use that address for any deployments or transactions for whatever network is selected.