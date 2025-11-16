Welcome to the Wireless_MS_1 wiki!

The "Received Constellations" graph E_b/N_0 = 10 dB illustrates the effect of Additive White Gaussian Noise (AWGN) on the transmitted symbols:
1. Noise Spreading: The ideal symbols ('x' marks) are surrounded by a cloud of received symbols (red dots). This spreading represents the noise that has distorted the signal's phase and amplitude during transmission.
2. Euclidean Distance and Errors: Demodulation works by mapping each received symbol to the closest ideal symbol (the grey lines connect them). The key factor is the minimum Euclidean distance between the ideal constellation points:
o 8-PSK has the smallest distance between its 8 points, making its clusters of received symbols the most likely to overlap, thus leading to the highest number of symbol errors for the same noise level.
o QPSK has a greater distance between points than 8-PSK, providing better noise immunity.
o For QPSK, the minimum distances for the first 20 symbols are generally larger than those for 8-PSK, reflecting the better noise performance.

QPSK is the Most Energy Efficient (Lowest BER):
•	The QPSK curve is located furthest to the left and drops the fastest (lowest BER for a given E_b/N_0). This is because the minimum distance between its constellation points is relatively large, requiring the least signal energy to overcome noise.
•	At 10 dB, QPSK has a very low BER of 1.33 \times 10{-5} (about 1 error in 75,000 bits).
• 8-PSK Trades Reliability for Efficiency (Highest BER):
•	The 8-PSK curve is located furthest to the right and above the QPSK curve. This demonstrates the fundamental trade-off in digital communication:
o	Spectral Efficiency: 8-PSK is the most spectrally efficient, transmitting 3 bits per symbol.
o	Reliability: Due to the closer constellation points, 8-PSK requires a much higher E_b/N_0 (more signal power) than QPSK to achieve the same BER. At 10 dB, its BER is 1.05 \times 10{-3} (about 1 error in 950 bits), over 75 times worse than QPSK.
• BASK Performance:
•	The BASK curve falls between QPSK and 8-PSK in the region between 5 dB and 10 dB.  At 10 dB, its BER is 7.93 \times 10{-4}, which is better than 8-PSK but significantly worse than QPSK.
