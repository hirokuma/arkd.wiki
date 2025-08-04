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