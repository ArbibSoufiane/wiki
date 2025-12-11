# Using a PFX Certificate with Apache on Linux

This guide explains how to install and configure a `.pfx` certificate on an Apache server running Linux.

---

## 1. What is a PFX File?

A `.pfx` (PKCS#12) file is a single file that contains:

- The SSL certificate
- The private key
- Optional intermediate/CA certificates

Before Apache can use it, you need to extract these components.

---

## 2. Extracting Certificate and Key

Use `openssl` to extract the necessary files from the `.pfx`:

```bash
# Extract private key
openssl pkcs12 -in /path/to/certificate.pfx -nocerts -nodes -out domain.key

# Extract SSL certificate
openssl pkcs12 -in /path/to/certificate.pfx -clcerts -nokeys -out domain.crt

# Extract CA/intermediate certificates (optional)
openssl pkcs12 -in /path/to/certificate.pfx -cacerts -nokeys -out ca_bundle.crt
