# Pass The Certificate(PtC)
**LOGIC**:

Users authenticate using a certificate + private key instead of password. So we steal/forge the cert, get a `TGT` and move laterally 
### PUBLIC KEY CRYPTOGRAPHY FOR INITIAL AUTHENTICATION (PKINIT)
[[https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-pkca/d0cf1763-3541-4008-a75f-a577fa5e8c5b]]
*PKINIT* is an extension of the kerberos protocol that allows the use of public key cryptography during initial authentication exchange. PKINIT supports user logons via: 
- smart cards
- which stores the private keys 

So, PtC refers to the technique of using `X.509` certificates to successfully obtain `TGTs`. It is used along side: 
- Attacks against *Active Directory Certificate Services*
[[https://www.specterops.io/assets/resources/Certified_Pre-Owned.pdf]]
- Shadow credential attacks
[[https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/f70afbcc-780e-4d91-850c-cfadce5bb15c]]

#### ADCS NTLM Relay Attack (ESC8)
[[https://specterops.io/wp-content/uploads/sites/3/2022/06/Certified_Pre-Owned.pdf]]

an NTLM relay attack targeting an ADCS HTTP endpoint
la