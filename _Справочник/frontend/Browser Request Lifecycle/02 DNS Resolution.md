> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

## DNS Resolution (Domain Name System)

When you enter a URL like `https://example.com`, the browser must translate the **domain name** (`example.com`) into an **IP address** (e.g., `93.184.216.34`) — this process is called **DNS resolution**.

### 🗂️ DNS Lookup Process

1. **Browser cache**:  
    The browser first checks its own internal DNS cache. If you’ve visited the domain recently, the IP might still be stored.
    
2. **Operating System (OS) cache**:  
    If not in the browser, the OS (e.g., Windows/macOS) maintains a system-wide DNS cache.
    
3. **Router cache**:  
    Your home router may also store DNS lookups to avoid redundant queries.
    
4. **ISP’s (Internet Service Provider) DNS server**:  
    If the domain is still unresolved, the request goes to the DNS server configured by your internet provider.

### 🔁 If Not Cached: Recursive Resolution Starts

If none of the above layers has the answer, a **recursive DNS resolver** (often run by your ISP or a public DNS service like Google DNS or Cloudflare) starts querying from the top of the DNS hierarchy:

1. **Root DNS servers (`.`)**
    
    - Tell which servers are responsible for each **Top-Level Domain (TLD)** like `.com`, `.ru`, `.kg`
        
2. **TLD servers**
    
    - For `example.com`, this would be the `.com` TLD server
        
    - It responds with a pointer to the **authoritative server** for `example.com`
        
3. **Authoritative name server**
    
    - Knows the actual IP address of `example.com` and responds with it.


## 👉 Next step:  [[03 TCP Handshake & TLS]]