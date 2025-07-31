# SUP Vesting Contracts deployments

## Base Mainnet Official Deployment

### Address :

`SupVestingFactory deployed at:  0x3985810F94A0A4bb24f34650D54E264AA61635B1`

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
  -n 4c4cc8a
-n  (dirty)

  SupVestingFactory deployed at:  0x3985810F94A0A4bb24f34650D54E264AA61635B1

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.010909749 gwei

Estimated total gas used for script: 4576658

Estimated amount required: 0.000049930190038842 ETH

==========================

##### base
✅  [Success] Hash: 0x18d880e26b3bbca83c913878e4cd5522ca7faa1e403be8f687e39f51c5d204f7
Contract Address: 0x3985810F94A0A4bb24f34650D54E264AA61635B1
Block: 33580637
Paid: 0.000014318999802876 ETH (2431878 gas * 0.005888042 gwei)


##### base
✅  [Success] Hash: 0x4cf7bfbc33fb1b8ef160f5f947fd2a4ec8370d2224dcdf0936fd0242ce61e473
Contract Address: 0x2680C23FEB82d7B49a9Fcc35c6776b7F2e11E683
Block: 33580637
Paid: 0.000006409893274418 ETH (1088629 gas * 0.005888042 gwei)

✅ Sequence #1 on base | Total Paid: 0.000020728893077294 ETH (3520507 gas * avg 0.005888042 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

## Base Mainnet Preliminary Deployment (TEST CONTRACTS)

### Address :

`SupVestingFactory deployed at:  0xcfbBEf6b17C6c508F035E225Cf105D9F497Aa6be`

### Logs :

```shell
FLUID_ADDRESS=0x1547A1FeBE691cE721FD3F60e94e444d60d6f716 \
VESTING_SCHEDULER_ADDRESS=0x7b77A34b8B76B66E97a5Ae01aD052205d5cbe257 \
GOVERNOR_ADDRESS=0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D \
TREASURY_ADDRESS=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
forge script script/vesting/DeployVesting.s.sol:DeployVestingScript --ffi --rpc-url $BASE_MAINNET_RPC_URL --broadcast --verify -vvv --etherscan-api-key $BASESCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  5031e64
 (dirty)

  SupVestingFactory deployed at:  0xcfbBEf6b17C6c508F035E225Cf105D9F497Aa6be

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.01749363 gwei

Estimated total gas used for script: 4494544

Estimated amount required: 0.00007862588975472 ETH

==========================

##### base
✅  [Success] Hash: 0x970ec9c7d46c6a63124f79682b9d038f9b45230cebebcfa0e379991d9e32898c
Contract Address: 0xcfbBEf6b17C6c508F035E225Cf105D9F497Aa6be
Block: 25943494
Paid: 0.000021908364258606 ETH (2368722 gas * 0.009249023 gwei)


##### base
✅  [Success] Hash: 0xa7748e7d9e1036b1da4790fa2a441d8d5e86123a2c6ffa4314482e2050956248
Contract Address: 0x84c8d437aEEE819631B012a2E82DBA6Dec4719De
Block: 25943494
Paid: 0.00001006867141826 ETH (1088620 gas * 0.009249023 gwei)

✅ Sequence #1 on base | Total Paid: 0.000031977035676866 ETH (3457342 gas * avg 0.009249023 gwei)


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
