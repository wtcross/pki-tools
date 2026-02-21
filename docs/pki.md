# Cross Solutions CA

```
pki_dir=/path/to/certificate-authority
root_ca_token_label="RootCA"
issuing_ca_label="IssuingCA"

mkdir $pki_dir \
    && cd $pki_dir \
    && mkdir -p certs config crl newcerts issuing/csr \
    && touch index.txt serial \
    && echo 1000 > serial \
    && cd config
```

## RootCA Setup

### 1. Initialize Nitrokey HSM2 (if not already initialized)

If the device is new, you must initialize it (set SO PIN and user PIN).

```bash
# Initialize HSM (this will prompt for new PINs)
pkcs11-tool \
    --module /usr/lib64/pkcs11/opensc-pkcs11.so  \
    --init-token \
    --init-pin \
    --label="${root_ca_token_label}" \
    --login
```

### 2. Create Root CA private key

Generate a P-384 elliptic curve key pair on the Nitrokey HSM2.

```bash
pkcs11-tool \
    --module /usr/lib64/opensc-pkcs11.so \
    --token-label="${root_ca_token_label}" \
    --login \
    --keypairgen \
    --key-type EC:secp384r1 \
    --id 01 \
    --label "root"
```

### 3. Create the Root CA Self-Signed Certificate

```bash
openssl req -new -x509 \
    -provider pkcs11 \
    -key "pkcs11:token=RootCA;object=root;type=private;id=%01" \
    -config create_root_cert.ini \
    -extensions v3_ca \
    -out ../certs/root.crt
```

Inspect the self-signed root certificate:

```bash
openssl x509 -noout -text -in ../certs/root.crt
```

## Issuing CA Setup

### 1. Initialize Nitrokey HSM2 (if not already initialized)

If the device is new, you must initialize it (set SO PIN and user PIN).

```bash
# Initialize HSM (this will prompt for new PINs)
pkcs11-tool \
    --module /usr/lib64/pkcs11/opensc-pkcs11.so  \
    --init-token \
    --init-pin \
    --label="${issuing_ca_token_label}" \
    --login
```

### 2. Create Issuing CA private key

Generate a P-384 elliptic curve key pair on the Nitrokey HSM2.

```bash
pkcs11-tool \
    --module /usr/lib64/opensc-pkcs11.so \
    --token-label="${issuing_ca_token_label}" \
    --login \
    --keypairgen \
    --key-type EC:secp384r1 \
    --id 01 \
    --label "issuing"
```

### 3. Generate a CSR for the Issuing CA

```bash
openssl req -new \
    -provider pkcs11 \
    -key "pkcs11:token=IssuingCA;object=issuing;type=private;id=%01?module-path=/usr/lib64/pkcs11/opensc-pkcs11.so" \
    -config create_issuing_csr.ini \
    -extensions v3_ca \
    -out ../issuing/csr/issuing.csr
```

### 4. Sign the Issuing CA CSR with the Root CA

```bash
openssl ca \
    -provider pkcs11 \
    -config sign_issuing_csr.ini \
    -extensions v3_issuing_ca \
    -in ../issuing/csr/issuing.csr \
    -out ../certs/issuing.crt
```

Inspect the self-signed issuing CA certificate:

```bash
openssl x509 -noout -text -in ../certs/issuing.crt
```
