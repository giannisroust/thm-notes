# Hexadecimal

Hex is base 16, using digits 0-9 then A-F for values 10-15. Unlike decimal,
it doesn't roll over at 9 — it keeps counting through A, B, C, D, E, F and
only rolls over to the next digit at "10" (which is 16 in decimal, not ten).

Each digit position is worth 16x the next position over, versus 10x in
decimal. So hex "20" isn't decimal 20, it's decimal 32 (2×16).

Examples:
- hex 10 = decimal 16
- hex 11 = decimal 17 (first roll over, one "16" plus one "1")
- hex 1F = decimal 31 (end of the second roll, one "16" plus 15)
- hex 20 = decimal 32 (2×16)
- hex 30 = decimal 48 (3×16)

No commands or scripts today — just conceptual.

**Takeaway:** hex doesn't roll over at 9 like decimal does, it rolls over
at 16 — each digit position is worth 16x the next one instead of 10x.
