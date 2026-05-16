# exchange orchestration pivot — feb 2023

top merchants (68% gmv) said: stop giving us deposit addresses, pull from binance.

feb 20 decision: first-class exchange connectors in monolith. new signups don't get static-address-only invoices after that (grandfathered old ones).

did NOT do in 2023: wallet signing, conversion between assets, fiat.

gmv ~€4.8m that year. MPAY-INC-41 in august — binance debug logging. vault refs after that.

monolith `src/connectors/binance.js` era.

wallet connector rfc stalled, capacity went to binance GA.

markus note from june retro: "the monolith is fine" — famous last words
