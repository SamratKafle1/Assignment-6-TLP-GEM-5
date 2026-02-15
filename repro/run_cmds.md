sed -i '/timings = \[MinorFUTiming(description="FloatSimd"/,/^class MinorDefaultPredFU/{
s/^\s*opLat = 6\s*$/    opLat = 1/
s/^\s*issueLat\s*=.*$//
/^\s*opLat = 1\s*$/a\    issueLat = 6
}' src/cpu/minor/BaseMinorCPU.py
