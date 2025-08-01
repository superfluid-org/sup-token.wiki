# SUP Vesting Contracts deployments

## Base Mainnet Official Deployment

### Address :

`SupVestingFactory deployed at:  0x3DF8A6558073e973f4c3979138Cca836C993E285`

### Logs :

```shell
SUP_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
VESTING_SCHEDULER_ADDRESS=0x7b77A34b8B76B66E97a5Ae01aD052205d5cbe257 \
ADMIN_ADDRESS=0x790513Af0074d0426d8ca688c97070F9f146e957 \
TREASURY_ADDRESS=0x5c0fDB8602D5721276179c51c81F0E50e36846a4 \
forge script script/vesting/DeployVesting.s.sol:DeployVestingScript --ffi --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER --broadcast --verify -vvv --etherscan-api-key $BASESCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION :
  -n abeca40
-n  (dirty)

  SupVestingFactory deployed at:  0x3DF8A6558073e973f4c3979138Cca836C993E285

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.02314509 gwei

Estimated total gas used for script: 4828016

Estimated amount required: 0.00011174486484144 ETH

==========================

##### base
✅  [Success] Hash: 0xcbb6052e1fb2115e0216e4a841c3eeb2b86ea9fbc13f7f66402960bee798a407
Contract Address: 0x3DF8A6558073e973f4c3979138Cca836C993E285
Block: 33631769
Paid: 0.000030257241733422 ETH (2530638 gas * 0.011956369 gwei)


##### base
✅  [Success] Hash: 0x52e790b40961904df83716b4c536c855099d8abe4625a0daa139e278b6002bd0
Contract Address: 0x78aeE98B5304B89689a0Ad650DfD128E01D887B4
Block: 33631769
Paid: 0.000014147026884549 ETH (1183221 gas * 0.011956369 gwei)

✅ Sequence #1 on base | Total Paid: 0.000044404268617971 ETH (3713859 gas * avg 0.011956369 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

## Base Sepolia :

### Address :

`SupVestingFactory deployed at:  0x83054E5C40a45ea883D4551576fCBe0eF21472ca`

### Logs :

```shell
FLUID_ADDRESS=0xFd62b398DD8a233ad37156690631fb9515059d6A \
VESTING_SCHEDULER_ADDRESS=0xF8c4eB09b51DD85cE315f76132F17f8FA5073e54 \
GOVERNOR_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
TREASURY_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
forge script script/vesting/DeployVesting.s.sol:DeployVestingScript --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast --verify -vvv --etherscan-api-key $BASESCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  5031e64
 (dirty)

  SupVestingFactory deployed at:  0x83054E5C40a45ea883D4551576fCBe0eF21472ca

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.000100636 gwei

Estimated total gas used for script: 4494547

Estimated amount required: 0.000000452313231892 ETH

==========================

##### base-sepolia
✅  [Success] Hash: 0xb1c3019c561fc0b38255bc3e4320e2971f4183d77f3b4d8cd57c9990aa4ec95c
Contract Address: 0x1996a3cA65728D84D3E70dd8A00586D34119E0bE
Block: 21453805
Paid: 0.000000109208482114 ETH (1088623 gas * 0.000100318 gwei)


##### base-sepolia
✅  [Success] Hash: 0x292f6dff16da6cc98a111587684a00f5d5bcae981a13a8423185129810d725cc
Contract Address: 0x83054E5C40a45ea883D4551576fCBe0eF21472ca
Block: 21453805
Paid: 0.000000237625453596 ETH (2368722 gas * 0.000100318 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.00000034683393571 ETH (3457345 gas * avg 0.000100318 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```
