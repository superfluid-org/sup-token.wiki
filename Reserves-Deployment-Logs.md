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

# Feb. 2025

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

# 31 Jan. 2025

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

# 20 Jan. 2025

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

# 13 Jan. 2025

## Ethereum Sepolia

### L1 Token Contract

```shell
OWNER=0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831 \
INITIAL_SUPPLY=1000000000000000000000000000 \
forge script script/token/DeploySupToken.s.sol:DeployL1SupToken --ffi --rpc-url $SEPOLIA_RPC_URL --broadcast -vvv --verify --etherscan-api-key ${ETHERSCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  d84f133

  Deploying "$SUP Token ERC20" with params:
    owner: 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
    initialSupply: 1000000000000000000000000000
  Deployer address 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  $SUP Token contract deployed at 0xe1F66A06c08911203e093303Eb9Ff07EdbFFe030

## Setting up 1 EVM.

==========================

Chain 11155111

Estimated gas price: 122.028709331 gwei

Estimated total gas used for script: 2447014

Estimated amount required: 0.298605960134887634 ETH

==========================

##### sepolia
✅  [Success] Hash: 0x92d519ef53e88058d456e259a02f597948f90b5eb5e644ad6da0540035cb797f
Contract Address: 0xe1F66A06c08911203e093303Eb9Ff07EdbFFe030
Block: 7481507
Paid: 0.129295304073069236 ETH (1882319 gas * 68.689368844 gwei)

✅ Sequence #1 on sepolia | Total Paid: 0.129295304073069236 ETH (1882319 gas * avg 68.689368844 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

## Base Sepolia

### L2 Token Contract

```shell
OWNER=0xE5C5334b701DEfC0698e854846b52ee4261BB6cd \
INITIAL_SUPPLY=0 \
REMOTE_TOKEN=0xe1F66A06c08911203e093303Eb9Ff07EdbFFe030 \
NATIVE_BRIDGE=0x4200000000000000000000000000000000000010 \
SUPERTOKEN_FACTORY=0x7447E94Dfe3d804a9f46Bf12838d467c912C8F6C \
forge script script/token/DeploySupToken.s.sol:DeployOPSupSuperToken --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast -vvv --verify --etherscan-api-key ${BASESCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  d84f133

  Deploying "SUP OP Bridged Super Token" with params:
    owner: 0xE5C5334b701DEfC0698e854846b52ee4261BB6cd
    initialSupply: 0
  Deployer address 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  $SUP OPBridgedSuperToken deployed at 0xFd62b398DD8a233ad37156690631fb9515059d6A
  --- SuperTokenFactory: 0x7447E94Dfe3d804a9f46Bf12838d467c912C8F6C
  --- NativeBridge: 0x4200000000000000000000000000000000000010
  --- RemoteToken: 0xe1F66A06c08911203e093303Eb9Ff07EdbFFe030

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.196009528 gwei

Estimated total gas used for script: 1907433

Estimated amount required: 0.000373875042021624 ETH

==========================

##### base-sepolia
✅  [Success] Hash: 0xd3d1ba7d02530088dc734cbe2663b5dbfd0eeebb121dd3cb58f77aa1dc23a913
Block: 20495695
Paid: 0.00000282007979603 ETH (28669 gas * 0.09836687 gwei)


##### base-sepolia
✅  [Success] Hash: 0x46abec06fbb26e45154255259c55758471cf2c013e4628522fd8c394091359e4
Contract Address: 0xFd62b398DD8a233ad37156690631fb9515059d6A
Block: 20495695
Paid: 0.00011763871043666 ETH (1195918 gas * 0.09836687 gwei)


##### base-sepolia
✅  [Success] Hash: 0x2c35ca089a6d381ffd762b4f34ff37f6b92e5cde50ef6ca2b290d2b8bb9f6dc8
Block: 20495695
Paid: 0.0000223007530977 ETH (226710 gas * 0.09836687 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.00014275954333039 ETH (1451297 gas * avg 0.09836687 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

### Locker Contracts

```shell
FLUID_ADDRESS=0xFd62b398DD8a233ad37156690631fb9515059d6A \
GOVERNOR_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
TREASURY_ADDRESS=0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB \
PAUSE_FACTORY_LOCKER_CREATION=false \
FLUID_UNLOCK_STATUS=false \
forge script script/Deploy.s.sol:DeployScript --ffi --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast -vvv --verify --etherscan-api-key ${BASESCAN_API_KEY}
[⠊] Compiling...
No files changed, compilation skipped
Script ran successfully.

== Logs ==
  GIT REVISION :
  d84f133


  *----------------------------------* DEPLOYMENT SETTINGS *---------------------------------*
  |
  | Deployer Address          : 0x48CA32c738DC2Af6cE8bB33934fF1b59cF8B1831
  | FLUID Token Address       : 0xFd62b398DD8a233ad37156690631fb9515059d6A
  | Governor Address          : 0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB
  | Treasury Address          : 0xe7143e87661418DEA122941e01Fdb3f9Acfd02aB
  | Factory Pause Status      : false
  | Locker Unlock Status      : false
  *------------------------------------------------------------------------------------------*

  *----------------------------------* DEPLOYMENT SUMMARY *----------------------------------*
  |                                                                                          |
  | FluidEPProgramManager (Logic)   : deployed at 0x151fAA8F7De5b32A32067000175DaAacA862B128 |
  | FluidEPProgramManager (Proxy)   : deployed at 0xA8f867fA115f64F9728Fc4fd4Ce959f12442a86E |
  | StakingRewardController (Logic) : deployed at 0xAe665c8154B15Bf4F7a3f813dB71D40624b7Dac7 |
  | StakingRewardController (Proxy) : deployed at 0xC2569d417f3f255b30966D21EB31fFCb76b05150 |
  | FluidLocker (Logic)             : deployed at 0x77769118b297Eb03D01cf7D093E4D135470707B6 |
  | FluidLocker (Beacon)            : deployed at 0xa67d2E26843793048990e3e8e0e7120Eb3cc8ad8 |
  | Fontaine (Logic)                : deployed at 0xf8dA8dF03A567FBc1A4e567bdA7C3883e6E674bB |
  | Fontaine (Beacon)               : deployed at 0xC853A70737259e245582Dd03947b49BD39BB2044 |
  | FluidLockerFactory (Logic)      : deployed at 0xd24f152086b2cd2BB4617cadd76c58C6dEFa3b94 |
  | FluidLockerFactory (Proxy)      : deployed at 0x9ecF49AC7E0F42B4D272dC95Cbfe0119454B1988 |
  *------------------------------------------------------------------------------------------*

## Setting up 1 EVM.

==========================

Chain 84532

Estimated gas price: 0.193382692 gwei

Estimated total gas used for script: 15568996

Estimated amount required: 0.003010774358217232 ETH

==========================

##### base-sepolia
✅  [Success] Hash: 0x21300e69eb3a1cca6b630d45a7ca426dfbf1f3bfff0658dd4d339d88aa257ff3
Contract Address: 0xC853A70737259e245582Dd03947b49BD39BB2044
Block: 20496038
Paid: 0.0000271743068376 ETH (286260 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x1016cb2be9e38e6ac1fa4f6f5492777e5423e24f9cf754e89c5fc781c28c93ce
Contract Address: 0xA8f867fA115f64F9728Fc4fd4Ce959f12442a86E
Block: 20496038
Paid: 0.00001915178240124 ETH (201749 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x8350cf986f240156a018668c6177c6e04d4ae41da1fae3c8f54a77da23d00745
Block: 20496038
Paid: 0.00000271420310592 ETH (28592 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x48f2a7210be9c3076b210470aaf68f4f9a649438fa7f034d15ebfe03afc52b29
Contract Address: 0xf8dA8dF03A567FBc1A4e567bdA7C3883e6E674bB
Block: 20496038
Paid: 0.00012803269690224 ETH (1348724 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0xbbc88d1783df543638990b4de3368f2da96884954b6ada711b91a5aadd3c65b7
Contract Address: 0xAe665c8154B15Bf4F7a3f813dB71D40624b7Dac7
Block: 20496038
Paid: 0.000075741284385 ETH (797875 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x487f2b4f6955d4720fe7207690570356bddabb7e843a75402b0e51eee56998df
Contract Address: 0x151fAA8F7De5b32A32067000175DaAacA862B128
Block: 20496038
Paid: 0.00036387560682144 ETH (3833144 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x31162de8fc8de565de8db8da22335a64afff5bdda947fa9aba881c47377a1d4d
Contract Address: 0xC2569d417f3f255b30966D21EB31fFCb76b05150
Block: 20496038
Paid: 0.00005661798061176 ETH (596426 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x05510872fe2e2d22247a983c6ac07897c6716ade8af2628156638f598b7c06c3
Contract Address: 0x77769118b297Eb03D01cf7D093E4D135470707B6
Block: 20496038
Paid: 0.000299027967219 ETH (3150025 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0xf78fb884df5ee7a48087464f89a123828984c4fd40560a2118eccbbb452ce8a9
Block: 20496038
Paid: 0.00000271420310592 ETH (28592 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x0575a554b1d445f6e839b34e53e050797a0f6e5a608154f1edff5846ad1ba419
Contract Address: 0xa67d2E26843793048990e3e8e0e7120Eb3cc8ad8
Block: 20496038
Paid: 0.0000271743068376 ETH (286260 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x92ea72c1df952eeeab3e464af171c4654521d07219c933eb7e549277fbe0abe7
Contract Address: 0xd24f152086b2cd2BB4617cadd76c58C6dEFa3b94
Block: 20496038
Paid: 0.00009993065129316 ETH (1052691 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x6653e7efb9e1f761a166713a6b5f5eb55e63b4bdbdb9e2731802896c441d16b5
Contract Address: 0x9ecF49AC7E0F42B4D272dC95Cbfe0119454B1988
Block: 20496038
Paid: 0.0000167966947944 ETH (176940 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x6836f4e82871aceaff2e3541712068724911b812458061bb7311a257b8191e12
Block: 20496038
Paid: 0.00000318609397188 ETH (33563 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0x0e47cf0866695e462554c4f89f8207d18d3944b809a703753aa04a785c38714b
Block: 20496038
Paid: 0.0000048480117732 ETH (51070 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0xdc691eb221d10b41f1bae52eda79c21a1e3804efe5057fd57867580f0fa684a2
Block: 20496038
Paid: 0.00000495888856488 ETH (52238 gas * 0.09492876 gwei)


##### base-sepolia
✅  [Success] Hash: 0xd5a7b138cb028081e918b43a959621ec311a8200bb915b5a8c7f7b0a0c2731d1
Block: 20496038
Paid: 0.0000031881824046 ETH (33585 gas * 0.09492876 gwei)

✅ Sequence #1 on base-sepolia | Total Paid: 0.00113513286102984 ETH (11957734 gas * avg 0.09492876 gwei)


==========================

ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

# 9 Dec. 2024

## Ethereum Sepolia

### L1 Token Contract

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

## Base Sepolia

### L2 Token Contract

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

### Locker Contracts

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

# 27 Nov. 2024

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

# 18 Nov. 2024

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
