MPAY-INC-41 — keys in logs

aug 22 2023, sev2, ~4h

binance connector debug logged prefix of api secret. staging log level copied to 2 prod pods by mistake. 30 day retention.

one merchant key rotated proactive. no external access seen.

fix: strip secrets in logger, rfc-018 vault. centralized scrubber still "next quarter" in 2024 notes.

removed debugLogCredentials in monolith 3.8.4.
