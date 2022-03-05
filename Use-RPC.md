# 1. Check the connectivity of the nodes
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "admin_peers",
    "params": []
}'
```
## Response
```shell
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "enode": "enode://af22c29c316ad069cf48a09a4ad5cf04a251b411e45098888d114c6dd7f489a13786620d5953738762afa13711d4ffb3b19aa5de772d8af72f851f7e9c5b164a@172.16.254.2:30303",
...
}
```

# 2. Get latest bloack number
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "eth_blockNumber",
    "params": []
}'
```

## Response
```shell
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": "0x3"
}
```

# 3. Get genesis account
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "eth_accounts",
    "params": []
}'
```

## Response
```shell
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": [
    **"0x08d1f47128f5c04d7a4aee69e90642645059acd6"** # genesis account wallet address
  ]
}
```

# 4. Get genesis account balance
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "eth_getBalance",
    "params": [
        **"0x08d1f47128f5c04d7a4aee69e90642645059acd6"**, # genesis account wallet address
        "latest"
    ]
}'
````

## Response
```shell
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": "0x19b21248a3ef280000" # balance is in hexadecimal number and in wei unit
}
```

# 5. Creact Account
## CURL
```shell
curl --location --request POST 'http://{node endpoint}:{node port}' \
--header 'Content-type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 5,
    "method": "personal_newAccount",
    "params": [
        "5uper53cr3t" # account password
    ]
}'
```

## Response
```shell
{
    "jsonrpc": "2.0",
    "id": 5,
    "result": **"0x2bc05c71899ecff51c80952ba8ed444796499118"** # new account wallet address
}
```

# 6. Unlock wallet
## CURL
```shell
curl --location --request POST 'http://{node endpoint}:{node port}' \
--header 'Content-type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 6,
    "method": "personal_unlockAccount",
    "params": [
        **"0x08d1f47128f5c04d7a4aee69e90642645059acd6"**, # genesis account wallet address
        **"5uper53cr3t"** # genesis account password
    ]
}'
```

## Response
```shell
{
    "jsonrpc": "2.0",
    "id": 6,
    "result": true
}
```

# 7. Send transaction
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 7,
    "method": "eth_sendTransaction",
    "params": [
        {
            "from": **"0x08d1f47128f5c04d7a4aee69e90642645059acd6"**, # genesis account wallet address
            "to": **"0x2bc05c71899ecff51c80952ba8ed444796499118"**, # new account wallet address
            "value": "0xf4240" # must be hexadecimal number and in wei unit
        }
    ]
}'
```

## Response
```shell
{
    "jsonrpc": "2.0",
    "id": 7,
    "result": **"0xa96de080dfcb9c5f908528b92d3df55a0e230cf4e48ae178bb220862c2a544c7"** # Transaction hash
}
```

# 8. Get transaction status
## CURL
```shell
curl --location --request POST '{node endpoint}:{node port}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": 8,
    "method": "eth_getTransactionByHash",
    "params": **["0xa96de080dfcb9c5f908528b92d3df55a0e230cf4e48ae178bb220862c2a544c7"]** # Transaction hash
}'
```

## Response
```shell
{
    "jsonrpc": "2.0",
    "id": 8,
    "result": {
        "blockHash": "0xf31b1a454f1cd35388476acead342fe93c02667ac99f136a36ef677c462ad04d",
        "blockNumber": "0x16f2",
        "from": "0x08d1f47128f5c04d7a4aee69e90642645059acd6",
        "gas": "0x5208",
        "gasPrice": "0x3b9aca00",
        "hash": "0xa96de080dfcb9c5f908528b92d3df55a0e230cf4e48ae178bb220862c2a544c7",
        "input": "0x",
        "nonce": "0x0",
        "to": "0x2bc05c71899ecff51c80952ba8ed444796499118",
        "transactionIndex": "0x0",
        "value": "0xf4240",
        "type": "0x0",
        "v": "0x99b",
        "r": "0xc32053edadd067e93480d76e24fcd03e9879335739c06804916cd292c380cad1",
        "s": "0x5f49f5b8c773babff4752abe6662d8f0a1b61e336b051954bd265bf13cd695e9"
    }
}
```