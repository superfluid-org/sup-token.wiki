# Token Contracts
## Ethereum Sepolia (FLUID ERC20)
### 9 Dec. 2024
```
OWNER=0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831 \
INITIAL_SUPPLY=1000000000000000000000000000 \
forge script script/DeployFluidToken.s.sol:DeployL1FluidToken --ffi --rpc-url $SEPOLIA_RPC_URL --broadcast -vvv
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  7cf935d
 (dirty)

  Deploying "FLUID Token ERC20" with params:
    owner: 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
    initialSupply: 1000000000000000000000000000
  Deployer address 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  $FLUID Token contract deployed at 0x50De94359BdCAE78674e6918519DF0220aEfD514

## Setting up 1 EVM.

==========================

Chain 11155111

Estimated gas price: 160.035246724 gwei

Estimated total gas used for script: 2486681

Estimated amount required: 0.397956607358883044 ETH

==========================

##### sepolia
✅  [Success]Hash: 0x676be9c91bb6a1bcf266aa99a9c3c4b9614299f72a52d70e49cf7462ad422d98
Contract Address: 0x50De94359BdCAE78674e6918519DF0220aEfD514
Block: 7244668
Paid: 0.147831998163441186 ETH (1913534 gas * 77.256008079 gwei)

✅ Sequence #1 on sepolia | Total Paid: 0.147831998163441186 ETH (1913534 gas * avg 77.256008079 gwei)
                                                                                                                                                                                                                                                                                                 

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.

Transactions saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/broadcast/DeployFluidToken.s.sol/11155111/run-latest.json

Sensitive values saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/cache/DeployFluidToken.s.sol/11155111/run-latest.json
```
## Base Sepolia (FLUIDx SuperToken)
### 9 Dec. 2024

```
OWNER=0xE5C5334b701DEfC0698e854846b52ee4261BB6cd \
INITIAL_SUPPLY=0 \
REMOTE_TOKEN=0x50De94359BdCAE78674e6918519DF0220aEfD514 \
NATIVE_BRIDGE=0x4200000000000000000000000000000000000010 \
SUPERTOKEN_FACTORY=0x7447E94Dfe3d804a9f46Bf12838d467c912C8F6C \
forge script script/DeployFluidToken.s.sol:DeployOPFluidSuperToken --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast -vvv
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  7cf935d
 (dirty)

  Deploying "FLUID OP Bridged Super Token" with params:
    owner: 0xE5C5334b701DEfC0698e854846b52ee4261BB6cd
    initialSupply: 0
  Deployer address 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  OPBridgedSuperToken deployed at 0x8366107974417E0e611fAbc8C38BeCbE199d502a
  --- SuperTokenFactory: 0x7447E94Dfe3d804a9f46Bf12838d467c912C8F6C
  --- NativeBridge: 0x4200000000000000000000000000000000000010
  --- RemoteToken: 0x50De94359BdCAE78674e6918519DF0220aEfD514

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.000100576 gwei

Estimated total gas used for script: 1937290

Estimated amount required: 0.00000019484487904 ETH

==========================

##### base-sepolia
✅  [Success]Hash: 0xd09cda369912e3056bc9543c965dc679c21bde657cd380f3cd1005f79b4dcbf1
Contract Address: 0x8366107974417E0e611fAbc8C38BeCbE199d502a
Block: 18997073
Paid: 0.000000062563325818 ETH (1219154 gas * 0.000051317 gwei)


##### base-sepolia
✅  [Success]Hash: 0x29017d8d6a15667259bd3c3047bc05ad375c3442df7b060c4d4121da5f369f24
Block: 18997073
Paid: 0.000000001471361024 ETH (28672 gas * 0.000051317 gwei)


##### base-sepolia
✅  [Success]Hash: 0xd5fb0da6a1982795afed40b580677f04c7e47c0d8be126d90c34c555b46117a5
Block: 18997073
Paid: 0.000000011638592966 ETH (226798 gas * 0.000051317 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.000000075673279808 ETH (1474624 gas * avg 0.000051317 gwei)
                                                                                                                                                                                                                                                                                                 

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.

Transactions saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/broadcast/DeployFluidToken.s.sol/84532/run-latest.json

Sensitive values saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/cache/DeployFluidToken.s.sol/84532/run-latest.json
```

# Locker Contracts
## Base Sepolia
### 9 Dec. 2024
```
FLUID_ADDRESS=0x8366107974417E0e611fAbc8C38BeCbE199d502a \
GOVERNOR_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
TREASURY_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
PAUSE_FACTORY_LOCKER_CREATION=false \
FLUID_UNLOCK_STATUS=true \
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast -vvv
[⠊] Compiling...
[⠰] Compiling 1 files with Solc 0.8.23
[⠔] Solc 0.8.23 finished in 2.38s
Compiler run successful!
Script ran successfully.

== Logs ==
  GIT REVISION :
  7cf935d
 (dirty)

  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | Deployer Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | FLUID Token Address       : 0x8366107974417E0e611fAbc8C38BeCbE199d502a
  | Governor Address          : 0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB
  | Treasury Address          : 0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB
  | Factory Pause Status      : false
  | Locker Unlock Status      : true
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0xf304464faAFD0F61d8048e410d75F9884696Fcc0 |
  | FluidEPProgramManager (Proxy)   : deployed at 0x724639D7525Cb68b227E5C40399d73d9590E88Ca |
  | StakingRewardController (Logic) : deployed at 0x7dB7683D2BdB443189d9C439cB5961faD47C1789 |
  | StakingRewardController (Proxy) : deployed at 0xAEe3b4d79917796821d3D0FE67554AD63c07242E |
  | FluidLocker (Logic)             : deployed at 0x29f88faC9464b2A356a286ED6bB52E554BD28B82 |
  | FluidLocker (Beacon)            : deployed at 0x967DB599E3F13c1D3DBf5681dc28d9739736f7b5 |
  | Fontaine (Logic)                : deployed at 0x2189FdFa41804D99a6D3BE6be01Ef0926ab54d9b |
  | Fontaine (Beacon)               : deployed at 0x1e9Ab15E663eA710241e786F5c2611E42011cfBC |
  | FluidLockerFactory (Logic)      : deployed at 0x99B6822ce3E201F7D8B8A3e50DF3C689c90Afa79 |
  | FluidLockerFactory (Proxy)      : deployed at 0xE7e0761ee3251EF9Ae0956b76cf42B4028Be1e8D |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.000075974 gwei

Estimated total gas used for script: 13851098

Estimated amount required: 0.000001052323319452 ETH

==========================

##### base-sepolia
✅  [Success]Hash: 0x3fff2e2c108229d1bae058f94aa075146ca2b82e57eeefb8311ba2335a7e03c1
Contract Address: 0x7dB7683D2BdB443189d9C439cB5961faD47C1789
Block: 18997163
Paid: 0.00000008116173247 ETH (809335 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x4bb2515af98342902d807919197047f435efe07d18004f3d42d0027e5f25cff7
Contract Address: 0xf304464faAFD0F61d8048e410d75F9884696Fcc0
Block: 18997163
Paid: 0.000000255833020352 ETH (2551136 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x3cd98a280540a50d4c2f793d8f184b47b4c7e890a2404392e8b7b6d6670e0562
Contract Address: 0x724639D7525Cb68b227E5C40399d73d9590E88Ca
Block: 18997163
Paid: 0.00000002038482355 ETH (203275 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xe9baca3956354808d2491026e874589d381bc25baf5c7afc39caab2440738a06
Contract Address: 0x2189FdFa41804D99a6D3BE6be01Ef0926ab54d9b
Block: 18997163
Paid: 0.000000128614272332 ETH (1282526 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xe60016f76342b13d1c5a85c269bbb51326ad41719742f9ab14ab16a6f1b4fa3a
Contract Address: 0xAEe3b4d79917796821d3D0FE67554AD63c07242E
Block: 18997163
Paid: 0.000000058800450982 ETH (586351 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x6ebd46b3fc52fbf0e161f222f837024db9f1495a50955de062b0be9561f2ff20
Block: 18997163
Paid: 0.000000002867664072 ETH (28596 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x871fbb775f14ba16fb22b1f79688330d2e7622a8ad3bc210711bef1192e9aa8b
Contract Address: 0x1e9Ab15E663eA710241e786F5c2611E42011cfBC
Block: 18997163
Paid: 0.000000028936772228 ETH (288554 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xc94349b9b398ef73f33a35eb5e8b122bdf2b386eb7b3226d0d80599ed08de18f
Contract Address: 0x29f88faC9464b2A356a286ED6bB52E554BD28B82
Block: 18997163
Paid: 0.00000031892834883 ETH (3180315 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x457bafc5a7cb1f4ac0d32b75cce20b02b71d52c296e6fc04970e83af890508f9
Block: 18997163
Paid: 0.000000002867664072 ETH (28596 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x4110d0c0763f99d5b61bee40f07bae08644cc593292a684e386721ccf719b346
Contract Address: 0x967DB599E3F13c1D3DBf5681dc28d9739736f7b5
Block: 18997163
Paid: 0.000000028936772228 ETH (288554 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x245867ee986dc661e3cd7b0ee91c20f1748114d665a28afdb1d5d6947058a37e
Contract Address: 0x99B6822ce3E201F7D8B8A3e50DF3C689c90Afa79
Block: 18997163
Paid: 0.000000105036469902 ETH (1047411 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xf97dc4ed69c14dbeb34ae49ae546f3f77790cdd29651264d662d2c611437677b
Block: 18997163
Paid: 0.000000005239433654 ETH (52247 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xfd5e170684181972655903916ce33797aff0b94c85583a03414d9a15c33697d4
Contract Address: 0xE7e0761ee3251EF9Ae0956b76cf42B4028Be1e8D
Block: 18997163
Paid: 0.000000017897930232 ETH (178476 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xbf1357a4ea6a9fa504ffe618a6473b89f0fdb6b47e215a20dbcf6f94c87488d1
Block: 18997163
Paid: 0.000000003366667304 ETH (33572 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0x5e39c286ccb504b97e474016a3bcadae8a5053682bf068e6fade4e1cc82889cb
Block: 18997163
Paid: 0.000000003366667304 ETH (33572 gas * 0.000100282 gwei)


##### base-sepolia
✅  [Success]Hash: 0xeab6d364f6c757915074e577ac00ab68221655801ecd1772d3d7ca560b1658b9
Block: 18997163
Paid: 0.0000000051244102 ETH (51100 gas * 0.000100282 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.000001067363099712 ETH (10643616 gas * avg 0.000100282 gwei)
                                                                                                                                                                                                                                                                                                 

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.

Transactions saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/broadcast/Deploy.s.sol/84532/run-latest.json

Sensitive values saved to: /Users/pierrelouvel/_dev/superfluid/fluid/packages/contracts/cache/Deploy.s.sol/84532/run-latest.json
```
### 27 Nov. 2024
```
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast -vvv

[⠒] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  adc84e9

  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | Deployer Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | FLUID Token Address       : 0x3A193aC8FcaCCDa817c174D04081C105154a8441
  | Governor Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | Treasury Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | Factory Pause Status      : false
  | Locker Unlock Status      : true
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0x0A393C254c012Ac019898422CcBA1a6830c4171C |
  | FluidEPProgramManager (Proxy)   : deployed at 0x794bFA6f7b8f2989CD232528c0831E16aE345778 |
  | StakingRewardController (Logic) : deployed at 0x6DB8B95ffd4CE57D640D4B62863506c509B703BC |
  | StakingRewardController (Proxy) : deployed at 0x3D0c68c4345E4Cf23CB24591a1382bD7FdeE6183 |
  | FluidLocker (Logic)             : deployed at 0x244c05A106b4f440137C0d984305B87769CE30c8 |
  | FluidLocker (Beacon)            : deployed at 0x94B30E0bCa10E9a2139317811e096558CED6a578 |
  | Fontaine (Logic)                : deployed at 0x808c35A9eaEE6a17634ae87309FFC95Eb6844c5b |
  | Fontaine (Beacon)               : deployed at 0x4644D67fda50f167b958339C86139145F9F9f158 |
  | FluidLockerFactory (Logic)      : deployed at 0x611E3E60f40f28C15a7a7128295b79C6d043Ba70 |
  | FluidLockerFactory (Proxy)      : deployed at 0x254e59DC79090F3C11D20102768a3a5EED8f6d23 |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.000001052 gwei

Estimated total gas used for script: 12957888

Estimated amount required: 0.000000013631698176 ETH

==========================

##### base-sepolia
✅  [Success]Hash: 0x4c85cd003cb55094f7c6b1bb3875433c13e73e3761d148a374e1b3ecc6029abc
Contract Address: 0x794bFA6f7b8f2989CD232528c0831E16aE345778
Block: 18479790
Paid: 0.000000000160383975 ETH (203275 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0xc8a5ecb646aa39b6cff264fcfb3e303284af42bd39a63c59ccb37c27de67f90c
Contract Address: 0x6DB8B95ffd4CE57D640D4B62863506c509B703BC
Block: 18479790
Paid: 0.000000000735350367 ETH (932003 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0xb63876ed3b60529972973525e4fc2cdd1d82ec920d1a921c589c6b103d3fdcf8
Contract Address: 0x0A393C254c012Ac019898422CcBA1a6830c4171C
Block: 18479790
Paid: 0.000000002009268978 ETH (2546602 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x0783c82fdb29eced2352d44f48f03d1ade642a6ee74ef4108c24bdaad7b5f75c
Block: 18479790
Paid: 0.000000000020353044 ETH (25796 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x65a444deba30e9b21b1e9159a34daf7985f1f26ac357595b44520633ddc53e6f
Contract Address: 0x808c35A9eaEE6a17634ae87309FFC95Eb6844c5b
Block: 18479790
Paid: 0.000000000594514656 ETH (753504 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x6b7d288246469df07370be890e8d098de5aaba44f7786788a4de4917e07c7dfa
Contract Address: 0x3D0c68c4345E4Cf23CB24591a1382bD7FdeE6183
Block: 18479790
Paid: 0.000000000462355578 ETH (586002 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0xca12a2df80074822268cd5aad8dda11146643a43ea1d4e8aca2efd8af6627ba0
Contract Address: 0x4644D67fda50f167b958339C86139145F9F9f158
Block: 18479790
Paid: 0.000000000227669106 ETH (288554 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x53c181a063b5923961fcbc9a2371e8ad26910eb47fa88ad95e10da7f03375eff
Block: 18479790
Paid: 0.000000000020353044 ETH (25796 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x2b23ddbde3c07d2dd7d8ee663f8810adad0b153d98f209d90ad82351994ec2df
Contract Address: 0x94B30E0bCa10E9a2139317811e096558CED6a578
Block: 18479790
Paid: 0.000000000227669106 ETH (288554 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0xd651e2a4f922f134eb4431034feb72c482e92fa1ef9aa6424405189324b3ceef
Contract Address: 0x244c05A106b4f440137C0d984305B87769CE30c8
Block: 18479790
Paid: 0.000000002352488712 ETH (2981608 gas * 0.000000789 gwei)


##### base-sepolia
✅  [Success]Hash: 0x084844aa0084f65028c00fd90e8f4766946e52bbe4d5ba5d099ee345db0cc5e4
Block: 18479791
Paid: 0.00000000004124748 ETH (52212 gas * 0.00000079 gwei)


##### base-sepolia
✅  [Success]Hash: 0xe61f4b7f07eda1a7b136e1399a2c3092576c633fbcca3f44d58f1dc9d858e04d
Block: 18479791
Paid: 0.000000000040369 ETH (51100 gas * 0.00000079 gwei)


##### base-sepolia
✅  [Success]Hash: 0x8e64179edd2cdb5ccb8361363ccdf06821601629fd9e8e228bdf590b51b00eb4
Contract Address: 0x611E3E60f40f28C15a7a7128295b79C6d043Ba70
Block: 18479791
Paid: 0.00000000082745469 ETH (1047411 gas * 0.00000079 gwei)


##### base-sepolia
✅  [Success]Hash: 0x2239d2fb0942af1b41f89e6744ad6c17fb446f4823fce386e398493e1438ec32
Contract Address: 0x254e59DC79090F3C11D20102768a3a5EED8f6d23
Block: 18479791
Paid: 0.00000000014099604 ETH (178476 gas * 0.00000079 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.000000007860473776 ETH (9960893 gas * avg 0.000000789 gwei)
                                                                                                                                                                                                                                                                                    

==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

## 18 Nov. 2024
```
== Logs ==
  GIT REVISION :
  8aa3402

  
  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |                                                                                    
  | Deployer Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | FLUID Token Address       : 0x3A193aC8FcaCCDa817c174D04081C105154a8441
  | Governor Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | Treasury Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | Factory Pause Status      : false
  | Locker Unlock Status      : true
  *------------------------------------------------------------------------------------------*
  
  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0xb183b05F37027d6A17d1dC0bfbF629dd3ebe6b8C |
  | FluidEPProgramManager (Proxy)   : deployed at 0xbDCa01AD2ae01827aEA8B323CE5457F642f9E7e1 |
  | StakingRewardController (Logic) : deployed at 0x66EB7fF73Eb504fB0D332bAC7c2CADc16Acc1A15 |
  | StakingRewardController (Proxy) : deployed at 0xef72D3cE2E917F721476966FF34880fB2A560644 |
  | FluidLocker (Logic)             : deployed at 0xb32D0Fe9E86607D6d81afe93A08406234AfB8cF3 |
  | FluidLocker (Beacon)            : deployed at 0xd1ac1cFb3c52c3D36886A0abd02c4892910A8919 |
  | Fontaine (Logic)                : deployed at 0x12B8CF66Dc2D350558262be48553CabFe43A784e |
  | Fontaine (Beacon)               : deployed at 0xA613A7Ace7f6e5447fcCCAb3dd1e3E969DEE1d31 |
  | FluidLockerFactory (Logic)      : deployed at 0x66eCdda65c94D4e84Dc3A55D64215B68c7eF870C |
  | FluidLockerFactory (Proxy)      : deployed at 0x3903e080aC5c2452A8e4adbE17b80C54DF53E8C1 |
  *------------------------------------------------------------------------------------------*
```