# Lessons

Recurring mistakes and how to avoid them.

- Silent voice with no errors: check the DAVE (E2EE) state before blaming the audio source. Bisect with a local tone (`-f lavfi -i sine=frequency=440`) instead of YouTube.
- Only one bot instance per token: a second instance steals the voice session and its logs end up in another terminal.
