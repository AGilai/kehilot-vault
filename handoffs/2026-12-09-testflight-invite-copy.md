# TestFlight installation and Kehilot invitation codes · 9 December 2026

An iPhone beta tester reported difficulty entering U and continued through the WhatsApp link. The screenshot identified Apple's TestFlight redemption dialog. Apple’s invitation installs the beta. Kehilot's separate six-character code goes in **I got an invite** after installation. The short-code input accepts U and lowercase u, converting to uppercase before lookup. The server also normalizes case. [Apple’s TestFlight guide](https://developer.apple.com/testflight/)

[PR #32](https://github.com/AGilai/kehilot/pull/32) at `0936d94b0ff7b9fce7066d205f1557dd50606598` clarifies the Hebrew and English beta WhatsApp instructions and the compact invitation. Both explicitly name Kehilot for entering the community code. The change is localized copy plus checks. The peer review and normal dev release are pending. The earlier keyboard proposal in PR #31 was closed after the screenshot established the screen.

The checks cover the three long-message variants in both languages, the compact message, U and u, and the existing invitation and runtime behavior. TypeScript and all **81** targeted tests passed. [Cloud verification](https://github.com/AGilai/kehilot/actions/runs/48290320494)
