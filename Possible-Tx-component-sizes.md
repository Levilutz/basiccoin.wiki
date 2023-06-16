To help set lower- and upper- bounds for certain data structures, it's helpful to know the ranges of sizes for DER-encoded ECDSA public keys, and ASN.1-encoded ECDSA signatures. These seem to be undocumented, so I ran a small test:

```go
pubSizes := make(map[int]int)
sigSizes := make(map[int]int)
for i := 0; i < 1000000; i++ {
	hash, _ := db.RandHash()
	priv, _ := db.NewEcdsa()
	pubDer, _ := db.MarshalEcdsaPublic(priv)
	sigAsn, _ := db.EcdsaSign(priv, hash)
	pubSizes[len(pubDer)] += 1
	sigSizes[len(sigAsn)] += 1
}
fmt.Println("pub")
for size, num := range pubSizes {
	fmt.Println(size, num)
}
fmt.Println("sig")
for size, num := range sigSizes {
	fmt.Println(size, num)
}
```
Output:
```
pub
91 1000000
sig
68 13
69 1949
70 249592
71 498540
72 249906
```

It seems clear that the public key will consistently be 91 bytes, while the signature seems to be <= 72 bytes without a clear lower bound. The signature's mean size is 70.996377 bytes.