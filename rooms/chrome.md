# TryHackMe Chrome Room – Complete Walkthrough

This walkthrough explains the intended solution path from start to finish.

---

# 1. Initial Files

Download and extract the challenge files:

```bash
unzip chromefiles-1697949492677.zip
```

You should get:

```text
traffic.pcapng
```

---

# 2. Analyze the PCAP

Open the capture in Wireshark:

```bash
wireshark traffic.pcapng
```

Check protocol hierarchy:

```text
Statistics → Protocol Hierarchy
```

You'll notice SMB traffic.

---

# 3. Export SMB Objects

Navigate to:

```text
File → Export Objects → SMB
```

You should see files similar to:

```text
wkssvc
srvsvc
transfer.exe
encrypted_files
```

Export everything.

---

# 4. Analyze transfer.exe

Determine file type:

```bash
file transfer.exe
```

Output:

```text
PE32 executable for MS Windows
```

Since it's a .NET executable:

```bash
monodis --assembly transfer.exe
```

or open it with:

```text
ILSpy
dnSpy
```

---

# 5. Reverse the Encryption

Decompiling reveals:

```csharp
Key:
PjoM95MpBdz85Kk7ewcXSLWCoAr7mRj1

IV:
lR3soZqkaWZ9ojTX
```

The program:

```text
files.zip
   ↓
AES Encrypt
   ↓
encrypted_files
```

Therefore we can reverse it.

---

# 6. Decrypt encrypted_files

Create:

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

key=b"PjoM95MpBdz85Kk7ewcXSLWCoAr7mRj1"
iv=b"lR3soZqkaWZ9ojTX"

with open("encrypted_files","rb") as f:
    ciphertext=f.read()

cipher=AES.new(key,AES.MODE_CBC,iv)
plaintext=unpad(cipher.decrypt(ciphertext),AES.block_size)

with open("files.zip","wb") as f:
    f.write(plaintext)

print("Decrypted.")
```

Install dependency:

```bash
python3 -m venv venv
source venv/bin/activate

pip install pycryptodome
```

Run:

```bash
python decrypt.py
```

Verify:

```bash
file files.zip
```

Expected:

```text
Zip archive data
```

Extract:

```bash
unzip files.zip
```

---

# 7. Inspect Extracted Files

Interesting files:

```text
AppData/Local/Google/Chrome/User Data/Default/Login Data

AppData/Local/Google/Chrome/User Data/Local State

AppData/Roaming/Microsoft/Protect/
```

---

# 8. Open Chrome Login Database

Check type:

```bash
file "Login Data"
```

Output:

```text
SQLite database
```

Open:

```bash
sqlite3 "Login Data"
```

List credentials:

```sql
SELECT origin_url,username_value,hex(password_value)
FROM logins;
```

Output:

```text
https://mysecuresite.thm/
Administrator

https://worksite.thm/
chrome
```

We now know:

### First URL

```text
https://mysecuresite.thm/
```

### Second URL

```text
https://worksite.thm/
```

Passwords are still encrypted.

---

# 9. Crack DPAPI Master Password

Generate DPAPI hash:

```bash
DPAPImk2john \
-S "S-1-5-21-3854677062-280096443-3674533662-1001" \
-mk AppData/Roaming/Microsoft/Protect/S-1-5-21-3854677062-280096443-3674533662-1001/8c6b6187-8eaa-48bd-be16-98212a441580 \
-c local > dpapi.txt
```

Crack with John:

```bash
john dpapi.txt \
--wordlist=/usr/share/wordlists/rockyou.txt
```

Recovered password:

```text
bubbles
```

This answers:

### Question 1

```text
bubbles
```

---

# 10. Generate DPAPI Prekey

Run:

```bash
pypykatz dpapi prekey password \
S-1-5-21-3854677062-280096443-3674533662-1001 \
bubbles
```

Output:

```text
31a620ca577e6ad02ae701673bee51d32aa5538b
16f809ed93fff267679b64095ec2ed54f20da076
266c0db66dda55bcf2a3bf948c9176f9d0073f30
...
```

Use the first value.

---

# 11. Decrypt Masterkey

```bash
pypykatz dpapi masterkey \
-o mk1.txt \
AppData/Roaming/Microsoft/Protect/S-1-5-21-3854677062-280096443-3674533662-1001/8c6b6187-8eaa-48bd-be16-98212a441580 \
31a620ca577e6ad02ae701673bee51d32aa5538b
```

This generates:

```text
mk1.txt
```

---

# 12. Decrypt Chrome Passwords

Run:

```bash
pypykatz dpapi chrome \
--logindata "AppData/Local/Google/Chrome/User Data/Default/Login Data" \
mk1.txt \
"AppData/Local/Google/Chrome/User Data/Local State"
```

Output:

```text
user: Administrator
pass: Sup3rPaS$w0rd1

user: chrome
pass: Sup3rSecuR3!
```

---

# Final Answers

### Q1

```text
bubbles
```

### Q2

```text
hxxps[://]mysecuresite[.]thm/
```

### Q3

```text
Sup3rPaS$w0rd1
```

### Q4

```text
hxxps[://]worksite[.]thm/
```

### Q5

```text
Sup3rSecuR3!
```

---

## Concepts Learned

* Wireshark SMB Object Extraction
* SMB File Exfiltration Analysis
* .NET Malware Reversing
* AES Key/IV Recovery
* AES-CBC File Decryption
* Chrome Credential Storage
* SQLite Forensics
* DPAPI Masterkey Cracking
* John the Ripper
* Pypykatz DPAPI Decryption
* Chrome Password Recovery

This room is a great example of combining **network forensics, malware analysis, Windows DPAPI, and browser credential extraction** into a single investigation chain.
