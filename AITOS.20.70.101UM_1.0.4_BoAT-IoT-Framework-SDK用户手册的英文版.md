**BoAT IoT Framework SDK**

|   | BoAT              |
|---|-------------------|
|   | AITOS.20.70.101UM |
|   |  1.0.             |

|   |
|---|

|           |   |       |        |
|-----------|---|-------|--------|
|           |   |       |        |
| 2020.4.2  |   | 1.0.0 |        |
| 2020.4.8  |   | 1.0.1 |        |
| 2020.4.21 |   | 1.0.2 |        |
| 2020.5.15 |   | 1.0.3 |        |
|           |   |       |        |
|           |   |       |        |
|           |   |       |        |

# 

## 

## 

|      |                         |
|------|-------------------------|
|      |                         |
| BoAT | Blockchain of AI Things |
|      |                         |
|      |                         |
|      |                         |
|      |                         |
| RPC  | Remote Procedure Call   |
|      |                         |
|      |                         |
|      |                         |
|      |                         |
|      |                         |

# 

**：**

PlatON（）

PlatONE

**：**

linux

**：**

linux/cygwin

**：**

## 

图 21

## SDK

22 BoAT IoT Framework SDK

## SDK

|                 |          |           |                                                                                     |
|-----------------|----------|-----------|-------------------------------------------------------------------------------------|
| **\<SDKRoot\>** |          |           |                                                                                     |
|                 | build    |           | Directory to store object and executable files                                      |
|                 | contract |           | Contract ABI and generated C interface file                                         |
|                 | docs     |           | API reference manual                                                                |
|                 | hwdep    |           | Hardware dependencies                                                               |
|                 |          | default   | A default pure software version for development                                     |
|                 | include  |           | Header files for application to include. Application \#include "boatiotsdk.h" only. |
|                 | lib      |           | Lib files for application to link with                                              |
|                 | sdk      |           | SDK source                                                                          |
|                 |          | cJSON     | An open source JSON parser                                                          |
|                 |          | include   | Header files for SDK internal use                                                   |
|                 |          | protocol  | Blockchain client protocol implementation                                           |
|                 |          | rlp       | RLP encoder                                                                         |
|                 |          | rpc       | Remote procedure call wrapper                                                       |
|                 |          | utilities | Utility APIs                                                                        |
|                 |          | wallet    | SDK entry API implementation                                                        |
|                 | tests    |           | Demo and tests                                                                      |
|                 | tools    |           | Tools for generating C interface from contract ABI                                  |

# SDK

## 

|                |                                          |          | **Target** |
|----------------|------------------------------------------|----------|------------|
| Host OS        | linux，                                  | Required |            |
| Target OS      | linux                                    |          | Required   |
| Compiler       | gcc， (9.3.0 is tested)                  | Required |            |
| Cross-compiler | arm-oe-linux-gnueabi-gcc 4.9.2 is tested | Required |            |
| Make           | GNU Make (4.3 is tested)                 | Required |            |
| Python         | Python 2.7 (Python 3 is also compatible) | Required |            |
| curl           | (7.55.1 is tested)                       | Required | Required   |
| OpenSSL        | openssl (1.1.1d is tested)               | Required | Required   |

## 

### SDK

/home/developer/project-blockchain/boatiotsdk

C:\\Users\\developer\\Documents\\project\\boatiotsdk

/home/developer/project+blockchain/boatiotsdk

C:\\Documents and Settings\\developer\\project\\boatiotsdk

### 

：

\<SDKRoot\>/external.env：

\<SDKRoot\>/hwdep/default/hwdep.env：

### SDK Option

\<SDKRoot\>/include/boatoptions.h

## 

|                                |   |
|--------------------------------|---|
| \<SDKRoot\>/tools/eth2c.py     |   |
| \<SDKRoot\>/tools/platon2c.py  |   |
| \<SDKRoot\>/tools/platone2c.py |   |

：

|                               |   |
|-------------------------------|---|
| \<SDKRoot\>/contract/ethereum |   |
| \<SDKRoot\>/contract/platon   |   |
| \<SDKRoot\>/contract/platone  |   |

## Host

：

1.  

    1.  

### 

：

1.  

    1.  

        1.  ：

            \$make boatlibs

### 

## 

### 

#### 

|    |   |
|----|---|
| CC |   |
| AR |   |

\$source cross_compiler_config.sh

\$. cross_compiler_config.sh

：

\$export

：

\${CC} -v

\${AR} -v

#### 

##### 

：

：

：

##### 

### 

#### Cygwin

：

|          |   |
|----------|---|
| find     |   |
| rm       |   |
| mkdir    |   |
| GNU make |   |

：

set PATH=%PATH%;\<Path_to_Cygwin\>\\bin

：

：

1.  

![](media/1463c8bad4d330ab02275ddcf84024a0.png)

1.  

![](media/63d4990c4a4df846ea0a8c943697e19a.png)

1.  

![](media/387319bd58a80b8fca7db9f99029196d.png)

1.  

![](media/60681d097728fa81240f336e985b351f.png)

1.  

![](media/31f79ee3894c37506296410511e8fc15.png)

1.  

![](media/f1d6e5ca6615ae309b3703afef2afd2f.png)

#### 

1.  

    1.  

## 

### 

：

|                                               |                                                       |         |
|-----------------------------------------------|-------------------------------------------------------|---------|
| \<SDKRoot\>/contract/ethereum/StoreRead.sol   | \<SDKRoot\>/contract/ethereum/StoreRead.json          |         |
| \<SDKRoot\>/contract/platone/my\_contract.cpp | \<SDKRoot\>/contract/platone/my_contract.cpp.abi.json | PlatONE |

：[https://truffleframework.com](https://truffleframework.com/)

：[https://platone.wxblockchain.com](https://platone.wxblockchain.com/)

：

| **Demo C**                           |   |
|--------------------------------------|---|
| \<SDKRoot\>/tests/case_30_ethereum.c |   |
| \<SDKRoot\>/tests/case_32_platone.c  |   |

：

1.  

    1.  ：

        1.  

            1.  

                1.  

                    1.  

### 

：

\$make tests

：\<SDKRoot\>/build/tests/boattest

## 

1.  

2.  

3.  

4.  

5.  

# 

## 

-   \<SDKRoot\>/include

-   \<SDKRoot\>/lib

-   

1.  

1.  

（1）：

libboatcontract.a libboatwallet.a libboathwdep.a

（2）：

\-lcurl -lcrypto

## 

：

BOAT_RESULT BoatIotSdktInit(void);

：

void BoatIotSdkDeInit(void);

## 

### 

：

1.  

2.  

3.  

4.  

BSINT32 BoatWalletCreate(BoatProtocolType protocol_type,

>   const BCHAR \*wallet_name_str,

>   const void \* wallet_config_ptr,

>   BUINT32 wallet_config_size);

**：**

| [in] | **protocol_type**      | The blockchain protocol. See boattypes.h for supported protocol.                                                                                                              |
|------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [in] | **wallet_name_str**    | A string of wallet name. If the given \<wallet_name_str\> is NULL, a one-time wallet is created. Otherwise a persistent wallet with the given name will be created or loaded. |
| [in] | **wallet_config_ptr**  | Configuration (e.g. crypto key) for the wallet. The exact configuration definition is determinted by the specified \<protocol_type\>.                                         |
| [in] | **wallet_config_size** | Size (in byte) of configuration specified by \<wallet_config_ptr\>.                                                                                                           |

**：**

This function returns the non-negative index of the loaded wallet.

It returns -1 if wallet creation fails.

**：**

>   BoatEthWalletConfig wallet_config;

>   BoatEthWallet \*wallet_ptr;

>   // Set Private Key

>   UtilityHex2Bin( wallet_config.priv_key_array,

>   32,

>   "0x84bbaa51f0530db722055a0aab7f89720d3f5c0ab7573f5c658bd5d1530af2a2",

>   TRIMBIN_TRIM_NO,

>   BOAT_FALSE);

>   wallet_config.chain_id = 1;

>   wallet_config.eip155_compatibility = 0;

>   // Set Node URL

>   wallet_config.node_url_str[BOAT_NODE_URL_MAX_LEN-1] = '\\0';

>   strncpy(wallet_config.node_url_str, "http://127.0.0.1:7545",
>   BOAT_NODE_URL_MAX_LEN-1);

>   // Create one-time wallet

>   index = BoatWalletCreate(BOAT_PROTOCOL_ETHEREUM,

>   NULL,

>   \&wallet_config,

>   sizeof(BoatEthWalletConfig));

>   // Create a new persistent wallet or overwrite an existed wallet

>   index = BoatWalletCreate(BOAT_PROTOCOL_ETHEREUM,

>   "boateth.keystore",

>   \&wallet_config,

>   sizeof(BoatEthWalletConfig));

>   // Load an existed persistent wallet

>   index = BoatWalletCreate(BOAT_PROTOCOL_ETHEREUM,

>   "boateth.keystore",

>   NULL,

>   sizeof(BoatEthWalletConfig));

### 

void BoatWalletUnload(BSINT32 wallet_index)

**：**

| [in] | **wallet_index** | The wallet index to unload.  |
|------|------------------|------------------------------|

### 

void BoatWalletDelete(BCHAR \* wallet_name_str)

**：**

| [in] | **wallet_name_str** | The wallet name to delete.  |
|------|---------------------|-----------------------------|

## 

：

BOAT_RESULT BoatEthWalletGeneratePrivkey(

>   BOAT_OUT BUINT8 priv_key_array[32]);

**：**

| [out] | **priv_key_array** | A 32-byte buffer to hold the generated private key.  |
|-------|--------------------|------------------------------------------------------|

**：**

This function returns BOAT_SUCCESS if private key is successfully generated.

Otherwise it returns one of the error codes.

## 

：

BOAT_RESULT BoatEthTransfer(BoatEthTx \*tx_ptr,

>   BCHAR \* value_hex_str);

**：**

| [in] | **tx_ptr**        | Transaction pointer.                                                                                                                                                                                        |
|------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [in] | **value_hex_str** | A string representing the value (Unit: wei) to transfer, in HEX format like "0x89AB3C". Note that decimal value is not accepted. If a decimal value such as "1234" is specified, it's treated as "0x1234".  |

**：**

This function returns BOAT_SUCCESS if transfer is successful.

Otherwise it returns one of the error codes.

## 

### 

：

address

bool

uint8

uint16

uint32

uint64

uint128

uint256

int8

int16

int32

int64

int128

int256

bytes1

bytes2

bytes3

bytes4

bytes5

bytes6

bytes7

bytes8

bytes9

bytes10

bytes11

bytes12

bytes13

bytes14

bytes15

bytes16

bytes17

bytes18

bytes19

bytes20

bytes21

bytes22

bytes23

bytes24

bytes25

bytes26

bytes27

bytes28

bytes29

bytes30

bytes31

bytes32

：

string

uint8

uint16

uint32

uint64

int8

int16

int32

int64

void

### 

：

BCHAR \* \<\>\_\<\>(\<\> \*tx_ptr, …);

：

BCHAR \* StoreRead_saveList(BoatEthTx \*tx_ptr, Bbytes32 newEvent);

：

-   

-   

：

contract StoreRead {

bytes32[] eventList;

function **saveList**(bytes32 newEvent) **public** {

eventList.push(newEvent);

}

function **readListLength**() **public** **view** returns (uint32 length_) {

length\_ = uint32(eventList.length);

}

}

：

"abi": [

{

**"constant": false**,

"inputs": [

{

"name": "newEvent",

"type": "bytes32"

}

],

"name": "**saveList**",

"outputs": [],

"payable": false,

"stateMutability": "nonpayable",

"type": "function"

},

{

**"constant": true**,

"inputs": [],

"name": "**readListLength**",

"outputs": [

{

"name": "length_",

"type": "uint32"

}

],

"payable": false,

"stateMutability": "view",

"type": "function"

}

]

### 

：

BOAT_RESULT BoatEthTxInit(BoatEthWallet \*wallet_ptr,

>   BoatEthTx \*tx_ptr,

>   BBOOL is_sync_tx,

>   BCHAR \* gasprice_str,

>   BCHAR \* gaslimit_str,

>   BCHAR \*recipient_str)

**：**

| [in] | **wallet_ptr**    | The wallet pointer that this transaction is combined with.                                                                                                                                                                                                      |
|------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [in] | **tx_ptr**        | Pointer a transaction object.                                                                                                                                                                                                                                   |
| [in] | **is_sync_tx**    | For a stateful transaction, specify BOAT_TRUE to wait until the transaction is mined. Specifiy BOAT_FALSE to allow multiple transactions to be sent continuously in a short time. For a state-less contract call, this option is ignored.                       |
| [in] | **gasprice**      | A HEX string representing the gas price (unit: wei) to be used in the transaction. Set \<gasprice\> = NULL to obtain gas price from network. BoatEthTxSetGasPrice() can later be called to modify the gas price at any time before the transaction is executed. |
| [in] | **gaslimit**      | A HEX string representing the gas limit to be used in the transaction. BoatEthTxSetGasLimit() can later be called to modify the gas limit at any time before the transaction is executed.                                                                       |
| [in] | **recipient_str** | A HEX string representing the recipient address, in HEX format like "0x19c91A4649654265823512a457D2c16981bB64F5". BoatEthTxSetRecipient() can later be called to modify the recipient at any time before the transaction is executed.                           |

**：**

This function returns BOAT_SUCCESS if initialization is successful.

Otherwise it returns one of the error codes.

**：**

BoatEthTx tx_ctx;

BOAT_RESULT result;

result = BoatEthTxInit(

>   wallet_ptr,

>   \&tx_ctx,

>   BOAT_TRUE,

>   NULL,

>   "0x333333",

>   "0x9e7f3ae22cf97939a2e4cd68dd33bb29268a1ec9");

### 

：

：

BCHAR \*result_str;

result_str = StoreRead_saveList(&tx_ctx, (BUINT8\*)"HelloWorld");

## 

Step 1：

Step 2.1：：

>   BOAT_RESULT BoatEthTxSetNonce(BoatEthTx \*tx_ptr,

>   BUINT64 nonce);

Step 2.2：：

>   BOAT_RESULT BoatEthTxSetValue(BoatEthTx \*tx_ptr,

>   BoatFieldMax32B \*value_ptr);

Step 3a：：

>   BOAT_RESULT BoatEthTxSetData(BoatEthTx \*tx_ptr,

>   BoatFieldVariable \*data_ptr);

：

<https://solidity.readthedocs.io/en/develop/abi-spec.html>

Step 4a：

>   BOAT_RESULT BoatEthTxSend(BoatEthTx \*tx_ptr);

Step 3b：

>   BCHAR \* BoatEthCallContractFunc(BoatEthTx \*tx_ptr,

>   BCHAR \*func_proto_str,

>   BUINT8 \*func_param_ptr,

>   BUINT32 func_param_len);

**：**

Step 1：

Step 2.1：：

>   BOAT_RESULT BoatPlatoneTxSetNonce(BoatEthTx \*tx_ptr,

>   BUINT64 nonce);

Step 2.2：：

>   BOAT_RESULT BoatPlatoneTxSetValue(BoatEthTx \*tx_ptr,

>   BoatFieldMax32B \*value_ptr);

Step 3a：：

>   BOAT_RESULT BoatPlatoneTxSetData(BoatEthTx \*tx_ptr,

>   BoatFieldVariable \*data_ptr);

：

{

>   TransactionType (unsigned 64bit，BigEndian),

>   FunctionName,

>   FunctionArgument1,

>   FunctionArgument2,

>   …

}

1.  

    1.  

        1.  

            1.  

                1.  

                    1.  

                        1.  

Step 4a：

>   BOAT_RESULT BoatPlatoneTxSend(BoatEthTx \*tx_ptr);

Step 3b：

>   BCHAR \* BoatPlatoneCallContractFunc(BoatPlatoneTx \*tx_ptr,

>   BUINT8 \*rlp_param_ptr,

>   BUINT32 rlp_param_len)

# 

1.  

2.  

3.  

4.  

    ：

    1.  

    2.  

    3.  

    4.  

    5.  

        ：

5.  

6.  

# 

## AT\^BCWALT

| Command                                                                             | Response(s)                                         |
|-------------------------------------------------------------------------------------|-----------------------------------------------------|
| **Write Command:**  \^BCWALT=\<protocol_type\>,\<wallet_name\>[,\<wallet_config\>]  | \^BCWALT: \<wallet_index\>  OK                      |
| **Test Command:**  \^BCWALT=?                                                       | +BCWALT: (list of supported \<protocol_type\>s)  OK |

：

：

\<protocol_type\>: integer type

>   1: Ethereum

>   2: Hyper Ledger Fabric (not yet supported)

>   3: PlatON

>   4: PlatONE

\<wallet_name\>: string type; a string of wallet name

\<wallet_config\>: string type;

>   A JSON string representing the wallet configuration of \<protocol_type\>.
>   The exact format is manufacture specific.

\<wallet_index\>: integer type; the index of the created wallet

## AT\^BUWALT

| Command                                         | Response(s)                                        |
|-------------------------------------------------|----------------------------------------------------|
| **Write Command:**  \^BUWALT=\<wallet\_index\>  | OK                                                 |
| **Test Command:**  \^BUWALT=?                   | +BUWALT: (list of loadeded \<wallet\_index\>s)  OK |

：

，

：

\<wallet_index\>: integer type; wallet index to unload, previously returned by
\^BCWALT

## AT\^BDWALT

| Command                                       | Response(s) |
|-----------------------------------------------|-------------|
| **Write Command:**  \^BDWALT=\<wallet_name\>  | OK          |

：

：

\<wallet_name\>: string type; the name of the wallet to delete

## AT\^BCALLFUNC

| Command                                                         | Response(s) |
|-----------------------------------------------------------------|-------------|
| **Write Command:**  \^BCALLFUNC=\<wallet_index\>,\<tx_object\>  | OK          |

：

：

\<wallet_index\>: integer type; wallet index combined with the contract call,
previously returned by \^BCWALT

\<tx\_object\>: string type;

>   A JSON string representing the transaction object as per the generated C
>   contract interface. The exact format is manufacture specific.

\<wallet_index\>: integer type; the index of the created wallet

## AT\^BTRANS

| Command                                                                | Response(s) |
|------------------------------------------------------------------------|-------------|
| **Write Command:**  \^BTRANS=\<wallet_index\>,\<recipient\>,\<value\>  | OK          |

：

\<wallet_index\>: integer type; wallet index combined with the transfer (the
payer), previously returned by \^BCWALT

\<recipient\>: string type;

>   A HEX string representing the recipient (payee) address.

\<value\>: integer type; the value to transfer, represented by the smallest
token unit of the protocol (e.g. for Ethereum, the unit is wei or 10-18 ether).

# 

1.  BoAT IoT Framework SDK Reference Manual, AITOS.20.70.100IF, V1.0.0
