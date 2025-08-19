# Overview
This document introduces the key pairs used for digital signatures. We'll use OpenSSL for key operations.

The authentication server signs character attributes in responses to these requests:
 * [Server Verifies Client](Yggdrasil-Server-Specifications#server-verifies-client)
 * [Query Character Attributes](Yggdrasil-Server-Specifications#query-character-attributes) (only when `unsigned=false`)

The authentication server exposes the public key through [API Metadata](Yggdrasil-Server-Specifications#api-metadata-fetching) for authlib-injector to access.

Note: Authentication servers should avoid changing keys. If using multiple server instances for load balancing, they should share the same key.

# Key Pair Generation and Handling
The following OpenSSL commands use standard input/output for operations. 
To use files, add parameters `-in <file>` and `-out <file>`.

## Generate Private Key
The key algorithm is RSA, recommended length is 4096 bits.

```
openssl genrsa 4096
```

The private key will be output to stdout.

## Generate Public Key from Private Key
```
openssl rsa -pubout
```

Reads private key from stdin, outputs public key to stdout.
