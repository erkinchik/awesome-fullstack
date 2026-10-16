> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

### 🌐 TCP (Transmission Control Protocol)

**TCP** is a core protocol of the Internet Protocol (IP) suite that ensures reliable, ordered, and error-checked delivery of data between devices.

- **Connection-oriented**: Requires a handshake before data transfer
    
- **Reliable**: Guarantees that data arrives in the correct order
    
- **Used for**: HTTP(S), FTP, SSH, email (SMTP/IMAP), etc.

Client                      Server
   | ---- SYN ------------> |
   | <--- SYN-ACK ---- --- |
   | ---- ACK ------------> |
### 🔄 Step-by-step:

1. **SYN (Synchronize):**  
    The client sends a **SYN** packet to the server to initiate the connection. It also includes the client’s initial sequence number.
    
2. **SYN-ACK (Synchronize-Acknowledge):**  
    The server responds with a **SYN-ACK** packet, acknowledging the client's SYN and sending its own sequence number.
    
3. **ACK (Acknowledge):**  
    The client sends an **ACK** back to confirm the connection is established.
    

✅ After this, both sides are synchronized and can begin data transfer.

## 🔒 TLS Handshake (Only if HTTPS)

### TLS (Transport Layer Security)

**TLS** is a cryptographic protocol that provides **end-to-end encryption**, **data integrity**, and **authentication** over a network connection.

- Used on top of TCP (e.g., in HTTPS)
    
- Ensures that third parties cannot read or tamper with data
    
- Replaces the older SSL protocol
    

> 🔐 TLS is what makes **HTTPS** secure.

If the URL uses `https://`, a **TLS handshake** occurs **immediately after the TCP handshake**, to establish an **encrypted and authenticated connection**.

### 🔐 Main goals of TLS Handshake:

- Agree on encryption algorithms (cipher suites)
    
- Verify the server’s identity via an SSL/TLS certificate
    
- Exchange keys to create a **shared symmetric encryption key**

📶 TLS Handshake Flow (Simplified)
Client                      Server
   | --- Client Hello ----->   |
   | <--- Server Hello ------|
   | <--- Certificate --------|
   | <--- Key Exchange ----|
   | --- Key Exchange ---->|
   | --- Finished ---------->|
   | <--- Finished ----------|

### 📋 Key Steps:

1. **Client Hello:**
    
    - Sends supported TLS versions, cipher suites, and a random value
        
    - Begins negotiation process
        
2. **Server Hello:**
    
    - Chooses TLS version and cipher suite
        
    - Sends its digital certificate (with public key)
        
    - May also send its own random value
        
3. **Certificate Verification:**
    
    - The browser validates the server’s certificate:
        
        - Is it signed by a trusted Certificate Authority (CA)?
            
        - Is it expired or revoked?
            
4. **Key Exchange:**
    
    - Client and server exchange key material (e.g. via Diffie-Hellman)
        
    - They both compute a shared **session key** (symmetric key)
        
5. **Finished Messages:**
    
    - Both sides confirm that further communication will be encrypted


## 👉 Next step:  [[04 HTTP Request]]