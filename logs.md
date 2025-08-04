https://t.me/arkade_os/661
```text
Sometimes sweep tx is not broadcast even when the VTXO expires. Is this normal?

1. arkd: createwallet, fund 10 BTC and 2 conf
2. ark-cli: init, fund 1 BTC and 1 conf
3. ark-cli: settle and generate blocks
4. Wait for VTXO expiration

* regtest
* ARKD_VTXO_TREE_EXPIRY=10(block) and ARKD_VTXO_TREE_EXPIRY=512(second)

It seems that the sweep tx is not broadcast when AfterNow() is true.
https://github.com/arkade-os/arkd/blob/v0.7.0/internal/core/application/sweeper.go#L167
```

## full log

* [20250803-time-sweep-fail.log](https://github.com/user-attachments/files/21569763/20250803-time-sweep-fail.log)
* [20250803-time-sweep-success.log](https://github.com/user-attachments/files/21569764/20250803-time-sweep-success.log)


## not broadcast sweep tx

```log
DEBU[0694] started confirmation stage for round: 34baeb4f-71e3-4b93-8af8-d9948e1631d6
DEBU[0694] round 34baeb4f-71e3-4b93-8af8-d9948e1631d6 aborted  error="not enough intents registered 0/1"
DEBU[0694] started registration stage for new round: c04b974c-a107-4ecc-9824-0e63d8f81c1a
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask in callback function
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: round id=780fc802-9342-405b-8fb1-afd4bfd27351
TRAC[0696] sweeper: 85084a3c5a8fef3ac398cd9316812f00513954929be1300a3311022281aba020
DEBU[0696] KUMA: findSweepableOutputs
DEBU[0696] KUMA: findSweepableOutputs: vtxoTree.Apply
DEBU[0696] KUMA: findSweepableOutputs: tx 85084a3c5a8fef3ac398cd9316812f00513954929be1300a3311022281aba020 isConfirmed=false height=0 blocktime=0
DEBU[0696] KUMA: findSweepableOutputs(preconf): 時間: blocktime=1754204617
DEBU[0696] KUMA: findSweepableOutputs(preconf): building sweepable batch output script
DEBU[0696] KUMA: GetSweepableBatchOutputs: vtxoTree 85084a3c5a8fef3ac398cd9316812f00513954929be1300a3311022281aba020
DEBU[0696] KUMA: AggregateKeys(): pubkey: 02409675b6808460e7ec6a17cc7e710791b04600938f4a0dd5e4ff781eefcdd92e
DEBU[0696] KUMA: AggregateKeys(): pubkey: 02992c10a793374862aa8680508e1e28bb9db757902335d19c8acd34b7c05ef000
DEBU[0696] KUMA: AggregateKeys(): FinalKey: 021c8ac3d3ba316d871d38391e9d17931ccd3fe2dfb1cdae541095011f193fa26f
DEBU[0696] KUMA: GetSweepableBatchOutputs:
  leaf.script 03010040b275205fea01251e7a7ce323e846d07aae701e031034ec299a5d1e746c88ab002782d9ac
  leaf.controlBlock c016a5af40618827c637c59e3c2619f41a35b255dfc6d9adf00e2db522918488fe
  internal key 16a5af40618827c637c59e3c2619f41a35b255dfc6d9adf00e2db522918488fe
DEBU[0696] KUMA: findSweepableOutputs(preconf): blockTimeCache=1754204617 + vtxoTreeExpiry=512 = expirationTime=1754205129
DEBU[0696] KUMA: findSweepableOutputs(preconf): we don't need to check the children, we already found a sweepable output
DEBU[0696] KUMA: findSweepableOutputs: exit with 1 sweepable outputs
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: batchOutputs 1
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: batch outputs expired at 1754205129, inputs: 1
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: AfterNow! expiredAt=1754205129
DEBU[0696] KUMA: computeSubTrees: inputs 1
DEBU[0696] KUMA: computeSubTrees: vtxoTree: [{85084a3c5a8fef3ac398cd9316812f00513954929be1300a3311022281aba020 cHNidP8BAGsDAAAAASUNIQDZX/ievBE2F8l+hsRUuCTQlt7S5KBZHi7ConR2AAAAAAD/////AgDh9QUAAAAAIlEg+IAOkSWMnse69sdi1kp2vAXREW7P45OntJFxvTOKa+4AAAAAAAAAAARRAk5zAAAAAAABE0DvtaMViwwciFf2ZD/kSUc5N/JUkmrPwdSu28kLapWJKgAQ9VV8Db7htk0jTXE1pr7AUVthmLk7zm8xC/qsNA1vDGNvc2lnbmVyAAAAACECQJZ1toCEYOfsahfMfnEHkbBGAJOPSg3V5P94Hu/N2S4MY29zaWduZXIAAAABIQKZLBCnkzdIYqqGgFCOHii7nbdXkCM10ZyKzTS3wF7wAAZleHBpcnkDAQBAAAAA map[]}]
DEBU[0696] KUMA: computeSubTrees: vtxoTreeNode: &{85084a3c5a8fef3ac398cd9316812f00513954929be1300a3311022281aba020 cHNidP8BAGsDAAAAASUNIQDZX/ievBE2F8l+hsRUuCTQlt7S5KBZHi7ConR2AAAAAAD/////AgDh9QUAAAAAIlEg+IAOkSWMnse69sdi1kp2vAXREW7P45OntJFxvTOKa+4AAAAAAAAAAARRAk5zAAAAAAABE0DvtaMViwwciFf2ZD/kSUc5N/JUkmrPwdSu28kLapWJKgAQ9VV8Db7htk0jTXE1pr7AUVthmLk7zm8xC/qsNA1vDGNvc2lnbmVyAAAAACECQJZ1toCEYOfsahfMfnEHkbBGAJOPSg3V5P94Hu/N2S4MY29zaWduZXIAAAABIQKZLBCnkzdIYqqGgFCOHii7nbdXkCM10ZyKzTS3wF7wAAZleHBpcnkDAQBAAAAA map[]}
DEBU[0696] KUMA: computeSubTrees: input 7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25:0, subTree <nil>
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: subtrees 0
DEBU[0696] KUMA[7674a2c22e1e59a0e4d2de96d024b854c4867ec9173611bc9ef85fd900210d25]: createTask: sweepInputs 0
DEBU[0699] started confirmation stage for round: c04b974c-a107-4ecc-9824-0e63d8f81c1a
DEBU[0699] round c04b974c-a107-4ecc-9824-0e63d8f81c1a aborted  error="not enough intents registered 0/1"
DEBU[0699] started registration stage for new round: 3b30f2df-aabe-45c8-976e-35bc3d618212
```

## broadcast sweep tx

```log
DEBU[0588] started confirmation stage for round: 80103aeb-c45c-4378-8f7b-cba2639b5e23
DEBU[0588] round 80103aeb-c45c-4378-8f7b-cba2639b5e23 aborted  error="not enough intents registered 0/1"
DEBU[0588] started registration stage for new round: b41130a2-9f5c-4510-96ed-93189ed4fe7e
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask in callback function
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: round id=1c77203a-4c3d-4573-96c2-7e2ea7517b9d
TRAC[0590] sweeper: 23462172bf69b8cabd569570b0bc8d8b0ea7f26e440939b01f288ac32a57e9d9
DEBU[0590] KUMA: findSweepableOutputs
DEBU[0590] KUMA: findSweepableOutputs: vtxoTree.Apply
DEBU[0590] KUMA: findSweepableOutputs: tx 23462172bf69b8cabd569570b0bc8d8b0ea7f26e440939b01f288ac32a57e9d9 isConfirmed=false height=0 blocktime=0
DEBU[0590] KUMA: findSweepableOutputs(preconf): 時間: blocktime=1754196325
DEBU[0590] KUMA: findSweepableOutputs(preconf): building sweepable batch output script
DEBU[0590] KUMA: GetSweepableBatchOutputs: vtxoTree 23462172bf69b8cabd569570b0bc8d8b0ea7f26e440939b01f288ac32a57e9d9
DEBU[0590] KUMA: AggregateKeys(): pubkey: 0323e14ce7af4293983dbaf4833f94b7528ef7a3c8e9ce56104421737888fbefa5
DEBU[0590] KUMA: AggregateKeys(): pubkey: 034967464a06a12cccfc094533b0de6217240ebc87faa1b95eba8433c4cacc1799
DEBU[0590] KUMA: AggregateKeys(): FinalKey: 0323187b2b28abacd9c76fc6b3899b4364e1b6208ea7c712bafd11cc32319effa5
DEBU[0590] KUMA: GetSweepableBatchOutputs:
  leaf.script 03010040b2752063d34cc626afb36281c43a9ec820730a1247ec44fc9e7eb5290453a4049f1fa8ac
  leaf.controlBlock c1b5e6875a934683dc74d8991f6dfbb50a93d9cc5dc50ff9bd5c7887490a57c34d
  internal key b5e6875a934683dc74d8991f6dfbb50a93d9cc5dc50ff9bd5c7887490a57c34d
DEBU[0590] KUMA: findSweepableOutputs(preconf): blockTimeCache=1754196325 + vtxoTreeExpiry=512 = expirationTime=1754196837
DEBU[0590] KUMA: findSweepableOutputs(preconf): we don't need to check the children, we already found a sweepable output
DEBU[0590] KUMA: findSweepableOutputs: exit with 1 sweepable outputs
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: batchOutputs 1
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: batch outputs expired at 1754196837, inputs: 1
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: inputs 1
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: input 0, vtxos 0
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: input 0, sweepableVtxos 1
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: sweepInputs 1
DEBU[0590] KUMA: BuildSweepTx: inputs 1
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: sweepTxId 5355d1e420fb3770cbc2d396143890429e6e3f44a5a2337ab3f095fc8a1df85b
DEBU[0590] KUMA[1c77203a-4c3d-4573-96c2-7e2ea7517b9d]: createTask() broadcast sweepTx
DEBU[0590] sweep tx broadcasted: 5355d1e420fb3770cbc2d396143890429e6e3f44a5a2337ab3f095fc8a1df85b
DEBU[0590] added or updated round 1c77203a-4c3d-4573-96c2-7e2ea7517b9d
DEBU[0590] round 1c77203a-4c3d-4573-96c2-7e2ea7517b9d fully swept
DEBU[0590] swept 1 vtxos
DEBU[0590] KUMA[1c77203a-4c3d-4573-96c2-7e2ea7517b9d]: RegisterEventsHandler
DEBU[0590] KUMA[1c77203a-4c3d-4573-96c2-7e2ea7517b9d]: scheduleSweepBatchOutput()
DEBU[0590] batch 011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e:0 sweeping scheduled at 2025-08-03 14:02:45
DEBU[0590] forwarded tx event to 0 listeners
DEBU[0590] KUMA[1c77203a-4c3d-4573-96c2-7e2ea7517b9d]: scheduleSweepBatchOutput(): expirationTimestamp=1754197365
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: schedule
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: vtxoTree: [{23462172bf69b8cabd569570b0bc8d8b0ea7f26e440939b01f288ac32a57e9d9 cHNidP8BAGsDAAAAAZ47DfS9kM2XzuvZo1nKF2h3Ss1qHcWodDIunFuschYBAAAAAAD/////AgDh9QUAAAAAIlEgEUJMAVMWwJ8TE4yNKM02cDy3uWZnkJzzx5dxOf0UL4QAAAAAAAAAAARRAk5zAAAAAAABE0AUlHSrxhRJOvvMFQWlMMI0usUQ5XG1I2bbjnAufgBqYKBkAcZx6jfcHZDdR5Nh6jGxfXfvLrY7w9vTKqLR6wIdDGNvc2lnbmVyAAAAACEDI+FM569Ck5g9uvSDP5S3Uo73o8jpzlYQRCFzeIj776UMY29zaWduZXIAAAABIQNJZ0ZKBqEszPwJRTOw3mIXJA68h/qhuV66hDPEyswXmQZleHBpcnkDAQBAAAAA map[]}]
DEBU[0590] KUMA[011672ac5b9c2e3274a8c51d6acd4a776817ca59a3d9ebce97cd90bdf40d3b9e]: createTask: vtxoTreeNode: &{23462172bf69b8cabd569570b0bc8d8b0ea7f26e440939b01f288ac32a57e9d9 cHNidP8BAGsDAAAAAZ47DfS9kM2XzuvZo1nKF2h3Ss1qHcWodDIunFuschYBAAAAAAD/////AgDh9QUAAAAAIlEgEUJMAVMWwJ8TE4yNKM02cDy3uWZnkJzzx5dxOf0UL4QAAAAAAAAAAARRAk5zAAAAAAABE0AUlHSrxhRJOvvMFQWlMMI0usUQ5XG1I2bbjnAufgBqYKBkAcZx6jfcHZDdR5Nh6jGxfXfvLrY7w9vTKqLR6wIdDGNvc2lnbmVyAAAAACEDI+FM569Ck5g9uvSDP5S3Uo73o8jpzlYQRCFzeIj776UMY29zaWduZXIAAAABIQNJZ0ZKBqEszPwJRTOw3mIXJA68h/qhuV66hDPEyswXmQZleHBpcnkDAQBAAAAA map[]}
DEBU[0590] KUMA: updateVtxoExpirationTime, 1754197365
DEBU[0593] started confirmation stage for round: b41130a2-9f5c-4510-96ed-93189ed4fe7e
DEBU[0593] round b41130a2-9f5c-4510-96ed-93189ed4fe7e aborted  error="not enough intents registered 0/1"
DEBU[0593] started registration stage for new round: 593b5509-2fce-4fc8-a5cf-156adb3b1994
```

### environment

```bash
export ARKD_PORT=7170
export ARKD_LOG_LEVEL=6
export ARKD_NO_MACAROONS=true
export ARKD_VTXO_TREE_EXPIRY=512
if [ $ARKD_VTXO_TREE_EXPIRY -ge 512 ]; then
        export ARKD_SCHEDULER_TYPE=gocron
else
        export ARKD_SCHEDULER_TYPE=block
fi
export ARKD_ROUND_INTERVAL=30
export ARKD_UNILATERAL_EXIT_DELAY=512
export ARKD_BOARDING_EXIT_DELAY=1024
export ARKD_DATADIR=./data/regtest
export ARKD_WALLET_ADDR=localhost:6060
export ARKD_ESPLORA_URL=http://localhost:3002
export ARKD_VTXO_MIN_AMOUNT=1
export ARKD_LIVE_STORE_TYPE=inmemory
export ARKD_EVENT_DB_TYPE=badger
export ARKD_DB_TYPE=sqlite
export ARKD_UNLOCKER_TYPE="env"
export ARKD_UNLOCKER_PASSWORD="$PASSWD"
export ARKD_ALLOW_ZERO_FEES="true"
```
