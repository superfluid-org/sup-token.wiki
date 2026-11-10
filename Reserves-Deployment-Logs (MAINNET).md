# 10 Nov. 2026 (v1.1.2) - Added Merkl claim function

- Date: Tue November 10 15:30:00 PM CET 2026
- Operator: 0xPilou
- Location: Paris, France
- PR: https://github.com/superfluid-org/sup-token/pull/57

## Base Mainnet

```shell
UPDATE_MERKL_DISTRIBUTOR=true forge script \
  script/upgrades/deploy-locker-upgrade.s.sol:DeployLockerUpgrade \
  --ffi --via-ir --optimizer-runs 200 \
  --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER -vvv \
  --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n c0e1715
-n  (dirty)

  DEPLOYING NEW `FluidLocker` IMPLEMENTATION CONTRACT ..........
  
  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | DEPLOYER                                : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                             : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | PROGRAM_MANAGER_ADDRESS                 : 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
  | STAKING_REWARD_CONTROLLER_ADDRESS       : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | FONTAINE_BEACON_ADDRESS                 : 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
  | IS_UNLOCK_AVAILABLE                     : true
  | DAO_TREASURY_ADDRESS                    : 0xac808840f02c47C05507f48165d2222FF28EF4e1
  | NONFUNGIBLE_POSITION_MANAGER_ADDRESS    : 0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1
  | ETH_SUP_POOL_ADDRESS                    : 0xBa154BEAa14172fF9384B82499732c669527d85D
  | SWAP_ROUTER_ADDRESS                     : 0x2626664c2603336E57B271c5C0b26F421741e481
  | MERKL_DISTRIBUTOR_ADDRESS               : 0x3Ef3D8bA38EBe18DB133cEc108f4D14CE00Dd9Ae
  |                                                                                    
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLocker (Logic)             : deployed at 0xeFCE33D495C3cC81a9E260F5bb98A5f9908f4706 |
  *------------------------------------------------------------------------------------------*
  

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.010625 gwei

Estimated total gas used for script: 6890032

Estimated amount required: 0.00007320659 ETH

==========================

##### base
✅  [Success] Hash: 0x0786f55ea92e9a50f356aec897dc6c14aa05ae551db02e97c307b03c2494965c
Contract Address: 0xeFCE33D495C3cC81a9E260F5bb98A5f9908f4706
Block: 55652980
Paid: 0.00003180015 ETH (5300025 gas * 0.006 gwei)

✅ Sequence #1 on base | Total Paid: 0.00003180015 ETH (5300025 gas * avg 0.006 gwei)
                                                                                                                                                                                                                                                                            

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

# 4 Feb. 2026 (V1.1.1) - Added helper view functions

- Date: Thu February 04 10:00:00 AM CET 2026
- Operator: 0xPilou
- Location: Paris, France
- PR: https://github.com/superfluid-org/sup-token/pull/49

## Base Mainnet 

```shell
forge script script/upgrades/deploy-locker-upgrade.s.sol:DeployLockerUpgrade --ffi --via-ir --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER --broadcast --verify 
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n 1019e6d

  DEPLOYING NEW `FluidLocker` IMPLEMENTATION CONTRACT ..........
  
  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | DEPLOYER                                : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                             : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | PROGRAM_MANAGER_ADDRESS                 : 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
  | STAKING_REWARD_CONTROLLER_ADDRESS       : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | FONTAINE_BEACON_ADDRESS                 : 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
  | IS_UNLOCK_AVAILABLE                     : true
  | DAO_TREASURY_ADDRESS                    : 0xac808840f02c47C05507f48165d2222FF28EF4e1
  | NONFUNGIBLE_POSITION_MANAGER_ADDRESS    : 0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1
  | ETH_SUP_POOL_ADDRESS                    : 0xBa154BEAa14172fF9384B82499732c669527d85D
  | SWAP_ROUTER_ADDRESS                     : 0x2626664c2603336E57B271c5C0b26F421741e481
  |                                                                                    
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLocker (Logic)             : deployed at 0x8D1e99Ed5b9056bAdf8fce00C9cD2313C2e88FF1 |
  *------------------------------------------------------------------------------------------*
  

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.005775991 gwei

Estimated total gas used for script: 6985382

Estimated amount required: 0.000040347503563562 ETH

==========================

##### base
✅  [Success] Hash: 0xc02813f136c6db7f627fa5a0c8945fec2b556f9e6f0b43de118d00120f4ee923
Contract Address: 0x8D1e99Ed5b9056bAdf8fce00C9cD2313C2e88FF1
Block: 41702145
Paid: 0.000015496200146448 ETH (5373371 gas * 0.002883888 gwei)

✅ Sequence #1 on base | Total Paid: 0.000015496200146448 ETH (5373371 gas * avg 0.002883888 gwei)
                                                                                                                                                                                                                                                                                                       

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
##
```

# 17 Nov. 2025 (V1.1) - TTE

- Date: Mon November 17 11:30:00 AM CET 2025
- Operator: 0xPilou
- Location: Paris, France

## Base Mainnet

```shell
PROGRAM_MANAGER_ADDRESS=0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a \
STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b \
SUP_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
FONTAINE_BEACON_ADDRESS=0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d \
UNLOCK_STATUS=true \
NONFUNGIBLE_POSITION_MANAGER_ADDRESS=0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1 \
ETH_SUP_POOL_ADDRESS=0xBa154BEAa14172fF9384B82499732c669527d85D \
SWAP_ROUTER_ADDRESS=0x2626664c2603336E57B271c5C0b26F421741e481 \
DAO_TREASURY_ADDRESS=0xac808840f02c47C05507f48165d2222FF28EF4e1 \
forge script script/upgrades/deploy-tte.s.sol:DeployTTE_PART_II --ffi --via-ir --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER -vvv --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n 63535a5

  DEPLOYING SPR CONTRACTS UPGRADE ..........
  
  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | DEPLOYER                            : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                         : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | PROGRAM_MANAGER_ADDRESS             : 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
  | STAKING_REWARD_CONTROLLER_ADDRESS   : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | FONTAINE_BEACON_ADDRESS             : 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
  | IS_UNLOCK_AVAILABLE                 : true
  | NONFUNGIBLE_POSITION_MANAGER_ADDRESS: 0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1
  | ETH_SUP_POOL_ADDRESS                : 0xBa154BEAa14172fF9384B82499732c669527d85D
  | SWAP_ROUTER_ADDRESS                 : 0x2626664c2603336E57B271c5C0b26F421741e481
  |                                                                                    
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLocker (Logic)             : deployed at 0x248858339eFeFF9482e59da36225F3622fE68B62 |
  *------------------------------------------------------------------------------------------*
  
  
  *----------------------------------* FOLLOWUP INSTRUCTIONS *-------------------------------*
  |                                                                                          |
  | Request DAO Multisig to upgrade following contract :                                     |
  |     - FluidLocker Beacon                                                                 |
  |                                                                                          |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.001220074 gwei

Estimated total gas used for script: 6269673

Estimated amount required: 0.000007649465015802 ETH

==========================

##### base
✅  [Success] Hash: 0xf1f4a5ba6f95f7fb538fb7009ecb3c10d442c0a323309c04f0ae03214a7cb489
Contract Address: 0x248858339eFeFF9482e59da36225F3622fE68B62
Block: 38293051
Paid: 0.0000040817987851 ETH (4822826 gas * 0.00084635 gwei)

✅ Sequence #1 on base | Total Paid: 0.0000040817987851 ETH (4822826 gas * avg 0.00084635 gwei)
                                                                                                                                                                                                                                                                                                       

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
##
```

# 13 Nov. 2025 (V1.0.3) - FluidLockerFactory fix

- Date: Thu November 13 10:00:00 AM CET 2025
- Operator: 0xPilou
- Location: Paris, France
- PR: https://github.com/superfluid-org/sup-token/pull/45

## Base Mainnet

```shell
LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c \
LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c \247535048b \
STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b \rImplementation --ffi --account SUP_DEPLOYER --rpc-url $BASE_MAINNET_RPC_URL forge script script/upgrades/deploy-factory-impl.s.sol:DeployFluidLockerFactoyrImplementation --ffi --account SUP_DEPLOYER --rpc-url $BASE_MAINNET_RPC_URL --broadcast --verify -vvv --etherscan-api-key $ETHERSCAN_API_KEY
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n 289bc03

  LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c
  STAKING_REWARD_CONTROLLER_ADDRESS 0xb19Ae25A98d352B36CED60F93db926247535048b
  FluidLockerFactory implementation deployed at:  0xB5483D44a98cC48FC9261ec71A0574114390676A

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.01090188 gwei

Estimated total gas used for script: 1461950

Estimated amount required: 0.000015938003466 ETH

==========================

##### base
✅  [Success] Hash: 0x52292015cc76c7b2c741d7e62f7461b0e9dcf2f0ccf7a8edc413fd35cf8ec8dc
Contract Address: 0xB5483D44a98cC48FC9261ec71A0574114390676A
Block: 38124473
Paid: 0.000006558533064 ETH (1124577 gas * 0.005832 gwei)

✅ Sequence #1 on base | Total Paid: 0.000006558533064 ETH (1124577 gas * avg 0.005832 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
##
```

# 7 Oct. 2025 (V1.0.2) - SIP-8

- Date: Thu October 07 10:00:00 AM CET 2025
- Operator: 0xPilou
- Location: Paris, France
- PR: https://github.com/superfluid-org/sup-token/pull/43

## Base Mainnet

### PART I :

```shell
LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c \
STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b \
SUP_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
PAUSE_FACTORY_LOCKER_CREATION=false \
forge script script/upgrades/deploy-sip8.s.sol:DeploySIP8_PART_I --ffi --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER -vvv --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n a203528
-n  (dirty)

  DEPLOYING SIP-8 PART I - CONTRACTS UPGRADE ..........


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | DEPLOYER                            : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                         : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | LOCKER_BEACON_ADDRESS               : 0x664161f0974F5B17FB1fD3FDcE5D1679E829176c
  | STAKING_REWARD_CONTROLLER_PROXY     : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | LOCKER_FACTORY_PAUSE_STATUS         : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLockerFactory (Logic)      : deployed at 0x2189E75cAf2785B9324a15C6df4608716598C055 |
  | StakingRewardController (Logic) : deployed at 0x85cC7AAB67037D573dE713E0122Ee22C195C9212 |
  | Fontaine (Logic)                : deployed at 0x45FF512Cd98963C8fB5302E53227BC8b21448B3c |
  *------------------------------------------------------------------------------------------*


  *----------------------------------* FOLLOWUP INSTRUCTIONS *-------------------------------*
  |                                                                                          |
  | Request DAO Multisig to upgrade following contracts :                                    |
  |     - FluidLockerFactory proxy                                                           |
  |     - StakingRewardController proxy                                                      |
  |     - Fontaine Beacon                                                                    |
  |                                                                                          |
  | Request DAO Multisig to create the `LP_DISTRIBUTION_POOL` and set Tax Allocation :       |
  |     - call `StakingRewardController::setupLPDistributionPool`                            |
  |     - call `StakingRewardController::setTaxAllocation`                                   |
  |                                                                                          |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.009162234 gwei

Estimated total gas used for script: 4336590

Estimated amount required: 0.00003973285234206 ETH

==========================

##### base
✅  [Success] Hash: 0x989fc8200a4ae2fc8ca81c8f78e923e1443946c339a3f7a7e58afef1eb079116
Contract Address: 0x2189E75cAf2785B9324a15C6df4608716598C055
Block: 36520240
Paid: 0.000005352812675535 ETH (1052691 gas * 0.005084885 gwei)


##### base
✅  [Success] Hash: 0x99c89c2d42092a2fb6fdfc5dba287caa0e3dce784fbfeb4ebc9762532dd71e1d
Contract Address: 0x45FF512Cd98963C8fB5302E53227BC8b21448B3c
Block: 36520240
Paid: 0.00000475726585945 ETH (935570 gas * 0.005084885 gwei)


##### base
✅  [Success] Hash: 0x89cc1d7387289046bf679db9320322d13dd96a115a80abd9cb9184d2783f7c83
Contract Address: 0x85cC7AAB67037D573dE713E0122Ee22C195C9212
Block: 36520240
Paid: 0.00000685227915853 ETH (1347578 gas * 0.005084885 gwei)

✅ Sequence #1 on base | Total Paid: 0.000016962357693515 ETH (3335839 gas * avg 0.005084885 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
##
```

### PART II :

```shell
PROGRAM_MANAGER_ADDRESS=0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a \
STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b \
SUP_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
FONTAINE_BEACON_ADDRESS=0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d \
UNLOCK_STATUS=false \
NONFUNGIBLE_POSITION_MANAGER_ADDRESS=0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1 \
ETH_SUP_POOL_ADDRESS=0x0000000000000000000000000000000000000000 \
SWAP_ROUTER_ADDRESS=0x2626664c2603336E57B271c5C0b26F421741e481 \
forge script script/upgrades/deploy-sip8.s.sol:DeploySIP8_PART_II --ffi --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER --via-ir -vvv --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n 9783c1c

  DEPLOYING SIP-8 PART II - CONTRACTS UPGRADE ..........


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | DEPLOYER                            : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                         : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | PROGRAM_MANAGER_ADDRESS             : 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
  | STAKING_REWARD_CONTROLLER_ADDRESS   : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | FONTAINE_BEACON_ADDRESS             : 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
  | IS_UNLOCK_AVAILABLE                 : false
  | NONFUNGIBLE_POSITION_MANAGER_ADDRESS: 0x03a520b32C04BF3bEEf7BEb72E919cf822Ed34f1
  | ETH_SUP_POOL_ADDRESS                : 0x0000000000000000000000000000000000000000
  | SWAP_ROUTER_ADDRESS                 : 0x2626664c2603336E57B271c5C0b26F421741e481
  |
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLocker (Logic)             : deployed at 0x3d90AC730a9aeF5085B01B72eDb90cb7cA182E55 |
  *------------------------------------------------------------------------------------------*


  *----------------------------------* FOLLOWUP INSTRUCTIONS *-------------------------------*
  |                                                                                          |
  | Request DAO Multisig to upgrade following contract :                                     |
  |     - FluidLocker Beacon                                                                 |
  |                                                                                          |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.010905306 gwei

Estimated total gas used for script: 6209915

Estimated amount required: 0.00006772102330899 ETH

==========================

##### base
✅  [Success] Hash: 0xb9f7134c0ddd64dd17019ed11f61e445316470b5d8a140532c546cf3c9b2a810
Contract Address: 0x3d90AC730a9aeF5085B01B72eDb90cb7cA182E55
Block: 36568539
Paid: 0.000028022883341472 ETH (4776858 gas * 0.005866384 gwei)

✅ Sequence #1 on base | Total Paid: 0.000028022883341472 ETH (4776858 gas * avg 0.005866384 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
##
```

# 28 Aug. 2025 (V1.0.1)

- Date: Thu August 28 10:00:00 AM CET 2025
- Operator: 0xPilou
- Location: Paris, France
- PR: https://github.com/superfluid-org/sup-token/pull/38

## Upgrade to V1.0.1 (Locker upgrade)

## Base Mainnet

```shell
SUP_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
TAX_DISTRIBUTION_POOL_ADDRESS=0xF0f494f4BD2C3A6bF8b49E6f798875301d944C0A \
PROGRAM_MANAGER_ADDRESS=0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a \
STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b \
FONTAINE_BEACON_ADDRESS=0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d \
UNLOCK_STATUS=false \
forge script script/upgrades/deploy-locker-impl.s.sol:DeployFluidLockerImplementation --ffi --rpc-url $BASE_MAINNET_RPC_URL --account SUP_DEPLOYER -vvv --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY

[⠊] Compiling...
No files changed, compilation skipped
Enter keystore password:
Script ran successfully.

== Logs ==
  GIT REVISION : -n 32e672a

  DEPLOYING SPR CONTRACTS UPGRADE ..........


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | DEPLOYER                            : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | SUP_ADDRESS                         : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | TAX_DISTRIBUTION_POOL_ADDRESS       : 0xF0f494f4BD2C3A6bF8b49E6f798875301d944C0A
  | PROGRAM_MANAGER_ADDRESS             : 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
  | STAKING_REWARD_CONTROLLER_ADDRESS   : 0xb19Ae25A98d352B36CED60F93db926247535048b
  | FONTAINE_BEACON_ADDRESS             : 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
  | IS_UNLOCK_AVAILABLE                 : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidLocker (Logic)             : deployed at 0x04A7D7485da244EDd5f99c821FBF0DBbE2abBC37 |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.006442656 gwei

Estimated total gas used for script: 4122097

Estimated amount required: 0.000026557252969632 ETH

==========================

##### base
✅  [Success] Hash: 0x0ee3b0d5fc9ff410d93467abb339ef9930f27640d50d798d1ded12f129ea873c
Contract Address: 0x04A7D7485da244EDd5f99c821FBF0DBbE2abBC37
Block: 34789678
Paid: 0.000011821147416144 ETH (3170844 gas * 0.003728076 gwei)

✅ Sequence #1 on base | Total Paid: 0.000011821147416144 ETH (3170844 gas * avg 0.003728076 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

# 17 Apr. 2025 (Locker Creation Fee)

- Date: Thu Apr 17 12:18:54 PM EEST 2025
- Operator: Miao
- Location: Lift99, Tallinn
- PR: https://github.com/superfluid-finance/fluid/pull/23

## Enable Locker Creation Fee on Base Mainnet

**Step 1: Upgrade FluidLockerFactory Impl**

```shell
$ LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c
  STAKING_REWARD_CONTROLLER_ADDRESS=0xb19Ae25A98d352B36CED60F93db926247535048b
  forge script script/upgrades/deploy-factory-impl.s.sol --ffi --broadcast --verify
== Logs ==
  GIT REVISION : 99bf825 (dirty)
  LOCKER_BEACON_ADDRESS=0x664161f0974F5B17FB1fD3FDcE5D1679E829176c
  STAKING_REWARD_CONTROLLER_ADDRESS 0xb19Ae25A98d352B36CED60F93db926247535048b
  FluidLockerFactory implementation deployed at:  0x939659D22aC378426EdF5e71Fc9bD5B89065F8A4

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.1 gwei

Estimated total gas used for script: 1515229

Estimated amount required: 0.0001515229 ETH

==========================

##### base
✅  [Success] Hash: 0x31096b5a5494f7932b1864836ef0404caff08e53c85842ecfbbfa8a71728809e
Contract Address: 0x939659D22aC378426EdF5e71Fc9bD5B89065F8A4
Block: 29046109
Paid: 0.000014722599612862 ETH (1165561 gas * 0.012631342 gwei)

✅ Sequence #1 on base | Total Paid: 0.000014722599612862 ETH (1165561 gas * avg 0.012631342 gwei)
```

**Step 2: DAO MultiSig to Upgrade FluidLockerFactory**

(TO BE COORDINATED.)

TODOs:

1. [ ] Lead of DAO MultiSig to propose `FluidLockerFactory.upgradeTo` with the new locker impl from "step 1".
2. [ ] Pass the threshold of 3 and execute the upgradeTo.
3. [ ] Make sure "packages/contracts/README.md" is up to date with the addresses.
4. [ ] Update UI to support the fee, when enabled
5. [ ] DAO to vote to set the fee.

# Feb. 2025 (Official Deployment)

## Base Mainnet

### Token Contracts

```shell
OWNER=0x011E5Ee334F9af11c631B362f1E0cbab4E15642a \
INITIAL_SUPPLY=0 \
REMOTE_TOKEN=0xD05001Db979ff2f1a3B2105875d3454E90dd2961 \
NATIVE_BRIDGE=0x4200000000000000000000000000000000000010 \
SUPERTOKEN_FACTORY=0xe20B9a38E0c96F61d1bA6b42a61512D56Fea1Eb3 \
forge script script/token/DeploySupToken.s.sol:DeployOPSupSuperToken --ffi --rpc-url $BASE_MAINNET_RPC_URL --broadcast --verify --etherscan-api-key $BASESCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  4e716b7
 (dirty)

  Deploying "SUP OP Bridged Super Token" with params:
    owner: 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
    initialSupply: 0
  Deployer address 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  $SUP OPBridgedSuperToken deployed at 0xa69f80524381275A7fFdb3AE01c54150644c8792
  --- SuperTokenFactory: 0xe20B9a38E0c96F61d1bA6b42a61512D56Fea1Eb3
  --- NativeBridge: 0x4200000000000000000000000000000000000010
  --- RemoteToken: 0xD05001Db979ff2f1a3B2105875d3454E90dd2961

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.010362006 gwei

Estimated total gas used for script: 1903692

Estimated amount required: 0.000019726067926152 ETH

==========================

##### base
✅  [Success] Hash: 0x7c803b44a92e832890e608060085ece7161a8090c01e791b81cc85f8a57818a6
Block: 26378644
Paid: 0.000000146760398835 ETH (25869 gas * 0.005673215 gwei)


##### base
✅  [Success] Hash: 0x0daad226c60b7088ef5878c5aaf34dde73bd9c518dd31d0183390ae4b41774ee
Contract Address: 0xa69f80524381275A7fFdb3AE01c54150644c8792
Block: 26378644
Paid: 0.00000678525591144 ETH (1196016 gas * 0.005673215 gwei)


##### base
✅  [Success] Hash: 0xca30523b998c35a13950b6a75ab016302db32c8f292a1fb10b7017efd81f6d9c
Block: 26378644
Paid: 0.00000128617457265 ETH (226710 gas * 0.005673215 gwei)

✅ Sequence #1 on base | Total Paid: 0.000008218190882925 ETH (1448595 gas * avg 0.005673215 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

### Locker Contracts

```shell
FLUID_ADDRESS=0xa69f80524381275A7fFdb3AE01c54150644c8792 \
GOVERNOR_ADDRESS=0xac808840f02c47C05507f48165d2222FF28EF4e1 \
TREASURY_ADDRESS=0xac808840f02c47C05507f48165d2222FF28EF4e1 \
PAUSE_FACTORY_LOCKER_CREATION=false \
FLUID_UNLOCK_STATUS=false \
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_MAINNET_RPC_URL --broadcast -vvv --verify --etherscan-api-key $BASESCAN_API_KEY
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  460c8ad
 (dirty)


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | Deployer Address          : 0x011E5Ee334F9af11c631B362f1E0cbab4E15642a
  | FLUID Token Address       : 0xa69f80524381275A7fFdb3AE01c54150644c8792
  | Governor Address          : 0xac808840f02c47C05507f48165d2222FF28EF4e1
  | Treasury Address          : 0xac808840f02c47C05507f48165d2222FF28EF4e1
  | Factory Pause Status      : false
  | Locker Unlock Status      : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0xee117cD6F04FB85c5bb1bBeB59Bf1F9E16E05764 |
  | FluidEPProgramManager (Proxy)   : deployed at 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a |
  | StakingRewardController (Logic) : deployed at 0x4f69302E435f6D6c9eD40719098B13265027D8C2 |
  | StakingRewardController (Proxy) : deployed at 0xb19Ae25A98d352B36CED60F93db926247535048b |
  | FluidLocker (Logic)             : deployed at 0xFfc5222f21170a1609af02A3e81f5a5C7b486C5A |
  | FluidLocker (Beacon)            : deployed at 0x664161f0974F5B17FB1fD3FDcE5D1679E829176c |
  | Fontaine (Logic)                : deployed at 0xbFe2ceE2Cc266f26Aaf434Ef69e390FC2a0033fA |
  | Fontaine (Beacon)               : deployed at 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d |
  | FluidLockerFactory (Logic)      : deployed at 0xf6EED68979870941AEF88914534F67d06Ae15B80 |
  | FluidLockerFactory (Proxy)      : deployed at 0xA6694cAB43713287F7735dADc940b555db9d39D9 |
  *------------------------------------------------------------------------------------------*

  ## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.006275172 gwei

Estimated total gas used for script: 15802554

Estimated amount required: 0.000099163744389288 ETH

==========================

##### base
✅  [Success] Hash: 0x311734119abe2d266271ff8e16314392e3f06de7b6f3ba0a7842688bff26413c
Contract Address: 0xA26FbA47Da24F7DF11b3E4CF60Dcf7D1691Ae47d
Block: 26550977
Paid: 0.00000104260558038 ETH (286260 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x9e19ec428d40dd7fd0e399c677d6407fcfb7ad3f95b80978082921400b0eaef4
Contract Address: 0xee117cD6F04FB85c5bb1bBeB59Bf1F9E16E05764
Block: 26550977
Paid: 0.000014831816487565 ETH (4072255 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x36174cf510d0d4371d332af41419c8f95bd4957d8b08d6666c07c253cd7d9f83
Contract Address: 0xb19Ae25A98d352B36CED60F93db926247535048b
Block: 26550977
Paid: 0.000002172324415394 ETH (596438 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x22df895473f2dc34acb8571edb09b8c0cf2a3d8907e4366824a04252c1081ff3
Contract Address: 0xFfc5222f21170a1609af02A3e81f5a5C7b486C5A
Block: 26550977
Paid: 0.000011256203089901 ETH (3090527 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0xa81aa633f442ca413f8b9d6d921bf6e37c604bbdeebd781402a6649ff5a982e0
Block: 26550977
Paid: 0.000000104136724496 ETH (28592 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x302cda427036e9b5822f49069ec8ef155f8ee973c33fae974749d1e2f1284642
Block: 26550977
Paid: 0.000000104136724496 ETH (28592 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0xfc9c54114eafc97f13e3a56edc93425714c0347b71f5b0c664ac927a05be5125
Contract Address: 0x4f69302E435f6D6c9eD40719098B13265027D8C2
Block: 26550977
Paid: 0.000002906034509581 ETH (797887 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0xa0dafd3ea4d3cde55a3bf9685d33ce308f5ba40193d2b78dd664444977ea93fb
Contract Address: 0x1e32cf099992E9D3b17eDdDFFfeb2D07AED95C6a
Block: 26550977
Paid: 0.000000734890154999 ETH (201773 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x2c42d2267bb9f733a33ae9b0db99e01025d7ab9e6ff85aeb322e89e37ef98df0
Contract Address: 0x664161f0974F5B17FB1fD3FDcE5D1679E829176c
Block: 26550977
Paid: 0.000001042649286336 ETH (286272 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0xf334211d795885fe99d9baf3d3df46da8a375d669f76ae1ab2f628ca0e758e4a
Contract Address: 0xbFe2ceE2Cc266f26Aaf434Ef69e390FC2a0033fA
Block: 26550977
Paid: 0.000004912272650012 ETH (1348724 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x3477f4a9a5cdc5bc83cae6be5ff94423016e74c832db6ae145bf37a3fb8f1da5
Contract Address: 0xA6694cAB43713287F7735dADc940b555db9d39D9
Block: 26550977
Paid: 0.000000644488027176 ETH (176952 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x74ece8b89a2b2253d926f4e54c45b5a0382eb9c41d028cff99b44e10aec3303d
Contract Address: 0xf6EED68979870941AEF88914534F67d06Ae15B80
Block: 26550977
Paid: 0.000003834072210633 ETH (1052691 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x9475b807b338a811fd9e245fa2082b920090339a5c1d87838dfd629836e91d31
Block: 26550977
Paid: 0.000000190259310794 ETH (52238 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x47a629d2d440f5e30149c88da63657c441159a573adc9947a75cec0dbb0402d7
Block: 26550977
Paid: 0.00000018600526441 ETH (51070 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0xdf7917cb3e532b7d55127451d5d3e86af5c9327125d933156904793b79b7afde
Block: 26550977
Paid: 0.000000122241916769 ETH (33563 gas * 0.003642163 gwei)


##### base
✅  [Success] Hash: 0x05ef36e11080e7a78b5b3c705e559935c6980077b6920f37637eabbdcb19be8c
Block: 26550977
Paid: 0.000000122241916769 ETH (33563 gas * 0.003642163 gwei)

✅ Sequence #1 on base | Total Paid: 0.000044206378269711 ETH (12137397 gas * avg 0.003642163 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

# 31 Jan. 2025 (Test Deployment)

## Base Mainnet

### Locker Contracts

```shell
FLUID_ADDRESS=0x1547A1FeBE691cE721FD3F60e94e444d60d6f716 \
GOVERNOR_ADDRESS=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
TREASURY_ADDRESS=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
PAUSE_FACTORY_LOCKER_CREATION=false \
FLUID_UNLOCK_STATUS=false \
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_MAINNET_RPC_URL --broadcast -vvv --verify --etherscan-api-key ${BASESCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  586e454
 (dirty)


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | Deployer Address          : 0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D
  | FLUID Token Address       : 0x1547A1FeBE691cE721FD3F60e94e444d60d6f716
  | Governor Address          : 0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31
  | Treasury Address          : 0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31
  | Factory Pause Status      : false
  | Locker Unlock Status      : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0xAdb88e0197FA97DD3dACdd3F46f2abB1B5EF1ABf |
  | FluidEPProgramManager (Proxy)   : deployed at 0x9385751199E73D89cd3d105D06a6Dc61882Fbf00 |
  | StakingRewardController (Logic) : deployed at 0xc9c40Ee9a27768ceb7AEc9690a13111797AD1d68 |
  | StakingRewardController (Proxy) : deployed at 0xf0Ba0166B9823736120b775bdaEfDd60A863635d |
  | FluidLocker (Logic)             : deployed at 0xFb1d096873bbeC298F2FbEAC42394C5cb92973c2 |
  | FluidLocker (Beacon)            : deployed at 0xffCdA4caB812e10Fd8c89AE56fA88Ce9660f688B |
  | Fontaine (Logic)                : deployed at 0x28D5c31FD29f1baCa7197Da48Fd1a6d0e0f460a8 |
  | Fontaine (Beacon)               : deployed at 0x1f6f372ebd7A50C6D4070a1501fac24B8DF0dd61 |
  | FluidLockerFactory (Logic)      : deployed at 0x38841b2D2386C3f7ca4585f2efb9E79b37726ad4 |
  | FluidLockerFactory (Proxy)      : deployed at 0x25963B2502F895D7d0953D147da97CCD12225380 |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.015050772 gwei

Estimated total gas used for script: 15802538

Estimated amount required: 0.000237840396459336 ETH

==========================

##### base
✅  [Success] Hash: 0x7192ea973a16ae9f1fdd1e6d2c9752f2bbbe44a303236169bc5a32c7c81cb959
Contract Address: 0x1f6f372ebd7A50C6D4070a1501fac24B8DF0dd61
Block: 25764606
Paid: 0.000002296836404352 ETH (286272 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0x2b5aea23aa51aa0a0262a863f7277371c3219ec3ffd0effbef1f580938ff62c0
Contract Address: 0x28D5c31FD29f1baCa7197Da48Fd1a6d0e0f460a8
Block: 25764606
Paid: 0.0000108209788542 ETH (1348700 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0x42d24129678eaf94834d09f79d348723bbdf49a2f16243c7d60652c2a0f8105d
Contract Address: 0xc9c40Ee9a27768ceb7AEc9690a13111797AD1d68
Block: 25764606
Paid: 0.000006401659638942 ETH (797887 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0x72774878631386c153b5fdbcd70eafa81ccf90bd168d7057be453a4eef279968
Contract Address: 0x9385751199E73D89cd3d105D06a6Dc61882Fbf00
Block: 25764606
Paid: 0.000001618878450618 ETH (201773 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0x1f5235d17749f40f2e08e67f7586d47266abb87485c2aff0b677ae696976a805
Block: 25764606
Paid: 0.000000229401221472 ETH (28592 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0x9b6ddb45d184da4c9de0ef43f211fce68fdd05e8b69146d6f23dfe2eae588304
Contract Address: 0xAdb88e0197FA97DD3dACdd3F46f2abB1B5EF1ABf
Block: 25764606
Paid: 0.00003267278508483 ETH (4072255 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0xff6196dad03adaa32bf5438692dccd38abb33f5c699729cb9176a9362c8eeb0e
Contract Address: 0xf0Ba0166B9823736120b775bdaEfDd60A863635d
Block: 25764606
Paid: 0.000004785380726508 ETH (596438 gas * 0.008023266 gwei)


##### base
✅  [Success] Hash: 0xab88f45acb48d6aac57754fb31d00863d524cd5535ac5fca5947e0530c9e52ef
Contract Address: 0xffCdA4caB812e10Fd8c89AE56fA88Ce9660f688B
Block: 25764607
Paid: 0.000002299827087936 ETH (286272 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x5eada814f0faf27555a1015c1d6b27b6cf5825f3542349d54dc4e4810cc10ebb
Contract Address: 0xFb1d096873bbeC298F2FbEAC42394C5cb92973c2
Block: 25764607
Paid: 0.000024828406936751 ETH (3090527 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x15de87314fe6ae11cf59d2095db72075a25ef0379bfb7f047cd5970aa51b6924
Block: 25764607
Paid: 0.000000229699922096 ETH (28592 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x6291a9a5573082a210d84d1a875404432ab7c44f9e9ffd42834fd0d03d153785
Contract Address: 0x38841b2D2386C3f7ca4585f2efb9E79b37726ad4
Block: 25764607
Paid: 0.000008457017371683 ETH (1052691 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x71441d753045ea8da0d1424916f842ed655bf4bd280320c40b3e819c4dc1ad19
Block: 25764607
Paid: 0.000000419665099694 ETH (52238 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0xc10e5af797b07ad1b03d33925740b80516f774f4800ae6db05c9c33bed3bb384
Block: 25764607
Paid: 0.00000041028172291 ETH (51070 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x07705af765b9c7fe6c1136f0d9acd41684ed1fddd140f912a58deba3ec16c852
Contract Address: 0x25963B2502F895D7d0953D147da97CCD12225380
Block: 25764607
Paid: 0.000001421581582776 ETH (176952 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0x0988088e450aa5706dc272ed566a99262812a92552ea9078fbcf418816e8690b
Block: 25764607
Paid: 0.000000269635509419 ETH (33563 gas * 0.008033713 gwei)


##### base
✅  [Success] Hash: 0xeac99bdb2bc5bfeab0609fad9928aaaf001a9e4405d4901829211db41b1769b8
Block: 25764607
Paid: 0.000000269635509419 ETH (33563 gas * 0.008033713 gwei)

✅ Sequence #1 on base | Total Paid: 0.000097431671123606 ETH (12137385 gas * avg 0.008029142 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

# 20 Jan. 2025 (Test Deployment)

## Base Mainnet

### L2 Token Contract

```shell
OWNER=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
INITIAL_SUPPLY=0 \
REMOTE_TOKEN=0x0000000000000000000000000000000000000000 \
NATIVE_BRIDGE=0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D \
SUPERTOKEN_FACTORY=0xe20B9a38E0c96F61d1bA6b42a61512D56Fea1Eb3 \
forge script script/token/DeploySupToken.s.sol:DeployOPSupSuperToken --ffi --rpc-url ${BASE_MAINNET_RPC_URL} --broadcast -vvv --verify --etherscan-api-key ${BASESCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
GIT REVISION :
6999ccf

Deploying "SUP OP Bridged Super Token" with params:
owner: 0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31
initialSupply: 0
Deployer address 0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D
$SUP OPBridgedSuperToken deployed at 0x1547A1FeBE691cE721FD3F60e94e444d60d6f716
--- SuperTokenFactory: 0xe20B9a38E0c96F61d1bA6b42a61512D56Fea1Eb3
--- NativeBridge: 0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D
--- RemoteToken: 0x0000000000000000000000000000000000000000

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.025141762 gwei

Estimated total gas used for script: 1907402

Estimated amount required: 0.000047955447122324 ETH

==========================

##### base

✅ [Success] Hash: 0x25fc864dc15b4cd07acc7d96a66e5c5318a33eefaf9f2095241c5b80613e4d65
Contract Address: 0x1547A1FeBE691cE721FD3F60e94e444d60d6f716
Block: 25290470
Paid: 0.00001564903836216 ETH (1195894 gas \* 0.01308564 gwei)

##### base

✅ [Success] Hash: 0xd1c34bdd92966946e5efeaa4d6b18179a899056435174cf875673be39f9a826e
Block: 25290470
Paid: 0.00000037515221316 ETH (28669 gas \* 0.01308564 gwei)

##### base

✅ [Success] Hash: 0xc958c89dc04efadd2a090781a93d4ba5bba42f188e7e81dc1df6f1f862c0e413
Block: 25290470
Paid: 0.0000029666454444 ETH (226710 gas \* 0.01308564 gwei)

✅ Sequence #1 on base | Total Paid: 0.00001899083601972 ETH (1451273 gas \* avg 0.01308564 gwei)

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

### Locker Contracts

```shell
FLUID_ADDRESS=0x1547A1FeBE691cE721FD3F60e94e444d60d6f716 \
GOVERNOR_ADDRESS=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
TREASURY_ADDRESS=0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31 \
PAUSE_FACTORY_LOCKER_CREATION=false \
FLUID_UNLOCK_STATUS=false \
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_MAINNET_RPC_URL --broadcast -vvv --verify --etherscan-api-key ${BASESCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  6999ccf


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | Deployer Address          : 0xdc36265ca4505021250F02d3b711Dd9e9F23aD3D
  | FLUID Token Address       : 0x1547A1FeBE691cE721FD3F60e94e444d60d6f716
  | Governor Address          : 0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31
  | Treasury Address          : 0xcE2f3002C4BaD18BC1c7C0a98d30aA84D15a6a31
  | Factory Pause Status      : false
  | Locker Unlock Status      : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0x9F6edf6F5F1F23B8D34120B69f78c10F73A8A14C |
  | FluidEPProgramManager (Proxy)   : deployed at 0x7797d88dD97AeD14183cbF790e5894AC89cF45A3 |
  | StakingRewardController (Logic) : deployed at 0x64683CdA7125dC49Ed1824Af9d3d052711ae3AcA |
  | StakingRewardController (Proxy) : deployed at 0x56e6CCbe6d1Ff3B7f8962e203802F95413F9E59F |
  | FluidLocker (Logic)             : deployed at 0x0260d4C6dcDa89a1F0EA3FB9abED6701b35A0E04 |
  | FluidLocker (Beacon)            : deployed at 0xb9A1c7224546FD76C9A1E4F574ab000F19366Df1 |
  | Fontaine (Logic)                : deployed at 0xB1cF9bb4B0652d287f7b3E4cBB5E6eE8C5B32750 |
  | Fontaine (Beacon)               : deployed at 0xaFa51013Aa99129DBc8c12Fd794D92aB52138612 |
  | FluidLockerFactory (Logic)      : deployed at 0x45C1A4ae075Fc498873B1E57CB22E9885Ec1B912 |
  | FluidLockerFactory (Proxy)      : deployed at 0xCaCb226C59e204149d323C569C495CBc1e8054FB |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 8453

Estimated gas price: 0.026128112 gwei

Estimated total gas used for script: 15740830

Estimated amount required: 0.00041127816921296 ETH

==========================

##### base
✅  [Success] Hash: 0x4a1f9d99df0fc904bc304eb359729e3de209732d17ae25f850ddd70758280020
Contract Address: 0xaFa51013Aa99129DBc8c12Fd794D92aB52138612
Block: 25290885
Paid: 0.00000388121069466 ETH (286260 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x74b638f4e8eda981c8eb003ab09f9604f9793daa50caf6c4f9f85fe10bcde7f5
Contract Address: 0x9F6edf6F5F1F23B8D34120B69f78c10F73A8A14C
Block: 25290885
Paid: 0.000054525939440439 ETH (4021579 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x007eedf2471c38b716353be798b510662cbd59cd381c1f4ef2b22644eb28b5de
Block: 25290885
Paid: 0.000000387660085872 ETH (28592 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0xd66ba3a1a9ad2b415b75c5b452bdec5fcf928f45c54ff2603eb7aea266a7186b
Contract Address: 0x56e6CCbe6d1Ff3B7f8962e203802F95413F9E59F
Block: 25290885
Paid: 0.000008086547089266 ETH (596426 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x781f2f5aa70fb33748cfe11337c66feb63160345c0bc5e1bf24c3683b500efc7
Contract Address: 0x64683CdA7125dC49Ed1824Af9d3d052711ae3AcA
Block: 25290885
Paid: 0.000010818024025467 ETH (797887 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x4f9fa0b4cd0bb528ed62cd38eded3cb64ee49dda59b75e726281436ba0714870
Contract Address: 0xB1cF9bb4B0652d287f7b3E4cBB5E6eE8C5B32750
Block: 25290885
Paid: 0.000018286459906884 ETH (1348724 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x9a59a109a7b105e52a4ca892a4baffa6e3d18db7733d624896ffcdedaad44f17
Contract Address: 0x7797d88dD97AeD14183cbF790e5894AC89cF45A3
Block: 25290885
Paid: 0.000002735544438501 ETH (201761 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x757dbb2e037d910883cab30ff8b64b71c54863d0445d81bc5e87faa7b44f5fa4
Contract Address: 0x0260d4C6dcDa89a1F0EA3FB9abED6701b35A0E04
Block: 25290885
Paid: 0.000041902256235615 ETH (3090515 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0xe20b211dd38bc26931649dd636615c9d90c8ebdc49f03278a9855e293b54e3a9
Block: 25290885
Paid: 0.000000387660085872 ETH (28592 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x3facb7b385581995c7d09d00317a69e323aa7cdd0e75fe7311fd0d8bb8c22d02
Contract Address: 0xb9A1c7224546FD76C9A1E4F574ab000F19366Df1
Block: 25290885
Paid: 0.00000388121069466 ETH (286260 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x77c5474fd853e135536a9c30dbf430278f6626555f7433f7c99cf337b64e9e8d
Contract Address: 0xCaCb226C59e204149d323C569C495CBc1e8054FB
Block: 25290885
Paid: 0.00000239901285654 ETH (176940 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x7a4336b6ec5df5e0ba5e550d848f61309e4579775a527709989f9b7f1192f328
Contract Address: 0x45C1A4ae075Fc498873B1E57CB22E9885Ec1B912
Block: 25290885
Paid: 0.000014272580845539 ETH (1052679 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0x794a5b1ba9a0518347b6dec4af2329867261448512e3cfbfdc30d14bb4bd9b7f
Block: 25290885
Paid: 0.000000708260617158 ETH (52238 gas * 0.013558341 gwei)


##### base
✅  [Success] Hash: 0xd7729d1b664a72457db5867c899c1eb2c10e2137ae3c773f0343863d73c54b03
Block: 25290886
Paid: 0.000000693667370834 ETH (51137 gas * 0.013564882 gwei)


##### base
✅  [Success] Hash: 0x765416042ca56091092747b73026bf848cd9838e465dddbec396461322814c2a
Block: 25290886
Paid: 0.000000455278134566 ETH (33563 gas * 0.013564882 gwei)


##### base
✅  [Success] Hash: 0x17a8b5b526d8043aa5d5b2f6c5ef4e4b109c2b12ea754819a4fd53b0d20282d6
Block: 25290886
Paid: 0.000000455278134566 ETH (33563 gas * 0.013564882 gwei)

✅ Sequence #1 on base | Total Paid: 0.000163876590656439 ETH (12086716 gas * avg 0.013559567 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```
