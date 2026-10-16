> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Браузер]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


## 🔍 Step 1: User Input

- When the user types into the browser’s address bar, the browser tries to determine whether the input is:
  - A **valid URL**
  - A **search query**
  - A **known shortcut or keyword**
  
- If it’s **not a full URL**, the browser may:
  - Autocomplete based on browsing history or bookmarks
  - Add `https://` or `www.`
  - Redirect to the default search engine

## 🌐 Step 2: URL Parsing

If the input is recognized as a valid URL, the browser parses it into the following components:

Example:  
`https://example.com/search?q=test`

- **Protocol**: `https` — indicates secure HTTP
- **Domain**: `example.com` — the host to connect to
- **Path**: `/search` — the route on the server
- **Query string**: `q=test` — parameters passed to the server

## 🗺️ Domain Structure: TLDs & ccTLDs

Domains have hierarchical structure, ending in **TLDs (Top-Level Domains)**:

- **gTLDs** (generic TLDs):  
  - `.com`, `.org`, `.net`, `.info`, etc.  
  - Used globally, not tied to a specific country

- **ccTLDs** (country-code TLDs):  
  - `.ru` (Russia), `.kg` (Kyrgyzstan), `.jp` (Japan), etc.  
  - Indicate a specific geographic region  
  - May affect DNS resolution location, search engine ranking, or legal regulation

Example:

- `https://yandex.ru` → ccTLD `.ru` → Russian site
- `https://gov.uk` → ccTLD `.uk` → UK government domain

Some TLDs are **restricted** (e.g., `.gov`, `.mil`), others are **open** for registration.

## 👉 Next step: [[02 DNS Resolution]]


