# Eth-Proof: MyToken

![Solidity](https://img.shields.io/badge/Solidity-0.8.26-363636?logo=solidity&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

A minimal token smart contract in Solidity that tracks a total supply and per-address balances, with `mint` and `burn` functions. It's a learning project that covers the core mechanics behind ERC-20 tokens.

## Contract at a glance

| Member | Type | What it does |
| --- | --- | --- |
| `tokenName` | `string public` | Token name (`"Sangam"`) |
| `tokenAbbrv` | `string public` | Token symbol (`"Sam"`) |
| `totalSupply` | `uint public` | Total tokens in existence, starts at 0 |
| `balances` | `mapping(address => uint) public` | Balance of each address |
| `mint(address, uint)` | function | Creates tokens: adds to `totalSupply` and to the address's balance |
| `burn(address, uint)` | function | Destroys tokens, only if the address holds at least that many |

## Try it in 2 minutes (Remix)

1. Open [Remix IDE](https://remix.ethereum.org) and create `myToken.sol` with the code from this repo.
2. Compile with Solidity **0.8.26**.
3. Deploy `MyToken` in the *Remix VM*.
4. Call `mint(<your address>, 100)`, then read `balances(<your address>)` and `totalSupply`: both show 100.
5. Call `burn(<your address>, 40)`: the balance and supply drop to 60. Burning more than the balance leaves both unchanged.

## Notes and next steps

`mint` and `burn` are public on purpose so the contract is easy to test. A production token would restrict them to an owner, emit `Transfer` events and implement the full ERC-20 interface. Planned:

- [ ] `onlyOwner` access control on `mint`
- [ ] `require` with an error message instead of a silent `if` in `burn`
- [ ] `Transfer` events and `transfer` / `approve` / `transferFrom`
- [ ] Hardhat or Foundry tests

## License

MIT
