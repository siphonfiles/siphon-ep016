# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a6_s2 | BAD 0.88 | four hundred thousand → 400 000 | One retired customer had kept the money from selling a flat in there, almost 400,000 euros, according to the lawyer. |
| a6_s3 | BAD 0.88 | four hundred thousand → 400 000 | One retired customer had kept the money from selling a flat in there, almost 400,000 euros, according to the lawyer. |
| a6_s4 | BAD 0.88 | four hundred thousand → 400 000 | One retired customer had kept the money from selling a flat in there, almost 400,000 euros, according to the lawyer. |
| a8_s2 | BAD 0.55 | ∅ → a number and a value | Remember that number, a number, and a value. |
| a8_s3 | OK 1.00 |  | Remember that number. |
| a8_s4 | BAD 0.75 | ∅ → and number | Remember that number. And number. |
| d7_s2 | BAD 0.80 | three hundred → 300; hair → ∅ | Investigators collected about 300 usable traces, fingerprints, shoe prints, |
| d7_s3 | BAD 0.86 | three hundred → 300 | investigators collected about 300 usable traces. Fingerprints, shoe prints, hair. |
| d7_s4 | BAD 0.86 | three hundred → 300 | Investigators collected about 300 usable traces, fingerprints, shoe prints, hair, |

8 lines to look at

## Words heard with low confidence (p < 0.5)

| line | words |
|---|---|
| a8_s2 | value.@3.2s p0.31 |
| d7_s3 | investigators@0.0s p0.48 |
