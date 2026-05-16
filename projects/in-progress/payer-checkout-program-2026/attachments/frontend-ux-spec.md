# Frontend UX specification — payer checkout

**owner:** @yasmin · **v1.1** · **route:** `/checkout/:linkId`

---

## layout

- Max width 520px centered  
- Dark theme (existing `index.css` tokens)  
- No merchant nav header on checkout route (header hidden in future — v1 shows logo only)

---

## step indicator

Horizontal 4-step: **Amount → Pay with → Authorize → Confirm**

States: `active`, `done`, default grey.

---

## step 1 — amount

- Pre-fill from payment link  
- Editable input + currency tag  
- CTA: **Continue** → creates session

---

## step 2 — integration grid

2-column tiles:

- Icon (emoji placeholder v1)  
- `displayName`  
- `category` subtitle  
- Badge **proxied** if `requiresProxy`

Hover: teal border.

---

## step 3 — authorize

- Title: `Authorize via {selectedIntegration}`  
- **Start authorization** button  
- Status line updates from poll messages  
- Binance/Coinbase: show mock redirect URL in dev  

Sub-states per doc 07 (wallet: no redirect).

---

## step 4 — confirm

- Summary list: amount, provider  
- CTA: **Confirm payment**

---

## success

- Green title “Payment submitted”  
- Transfer id monospace  
- No auto-redirect v1 (merchant may add `successUrl` later)

---

## responsive

- Mobile: single column grid  
- Min tap target 44px  

---

## accessibility backlog

- Focus trap in modal (WC)  
- `aria-live` on auth status  
- Screen reader labels for steps  

---

_figma: “Checkout 2026” file node 12:44 — @yasmin_
