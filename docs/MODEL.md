# Coptic Calendar · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

The Coptic calendar preserves the Egyptian pattern with a fixed four-year intercalation. Its Era of the Martyrs begins with the Diocletian era at Julian 29 August 284. Tout starts the year. The additional short month is a period in its own right.

Epoch E is day 1825030, the first day of year 1 on the underlying count. Use A(Y)=E+365(Y−1)+floor(Y/4). Years congruent to 3 modulo 4 add a sixth day after the five epagomenal days. The cycle is 1461 days. The last day of the short period is obtained from the next year start minus one.

Form twelve 30-day months and a thirteenth short period. The offset of a valid date is 30(M−1)+D−1. For decoding, find A(Y)≤J<A(Y+1) then divide J−A(Y) by 30. Add one to quotient and remainder to obtain month and day. Keep the short month ordinary in the special field. For Y>0 return auxiliary 1 and Y. For earlier dates return auxiliary 0 and 1−Y.
