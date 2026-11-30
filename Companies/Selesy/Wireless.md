(4) Ubiquiti Unifi AC Pro Access points

Channel plan (per Gemini)

---

Here is a complete, Markdown-formatted reference for your four UniFi UAP-AC-PRO access points.

  

# UniFi UAP-AC-PRO Wi-Fi Channel & Radio Plan

## Summary Matrix

| **Access Point** | **Location**                            | **2.4 GHz (20 MHz)**  | **5 GHz (40 MHz, Non-DFS)** | **5 GHz Alt (80 MHz, w/ DFS)**  |
| ---------------- | --------------------------------------- | --------------------- | --------------------------- | ------------------------------- |
| **AP 1**         | Downstairs (Zone A — below tin ceiling) | **Ch 1**              | **Ch 36** _(36 + 40)_       | **Ch 36** _(36–48, Non-DFS)_    |
| **AP 2**         | Downstairs (Zone B — middle)            | **Ch 6**              | **Ch 149** _(149 + 153)_    | **Ch 149** _(149–161, Non-DFS)_ |
| **AP 3**         | Downstairs (Zone C — ~50 ft north)      | **Ch 11**             | **Ch 44** _(44 + 48)_       | **Ch 100** _(100–112, DFS)_     |
| **AP 4**         | Upstairs (above tin ceiling)            | **Ch 1** _(or Ch 11)_ | **Ch 157** _(157 + 161)_    | **Ch 52** _(52–64, DFS)_        |

## 2.4 GHz Radio Plan

- **Channel Width:** **20 MHz** on all four APs (never 40 MHz; 40 MHz consumes two-thirds of the 2.4 GHz band and causes severe interference).
    
- **Transmit Power:** **Low** or **Medium** (prevents oversized, overlapping cells and sticky clients).
    
- **Channel Assignments:**
    
    - **Downstairs APs (1, 2, 3):** **1**, **6**, and **11** (one per AP; the only three non-overlapping 20 MHz channels in North America).
        
    - **Upstairs AP (4):** **Channel 1** (or **Channel 11**). Because the tin ceiling shields the upstairs zone from the downstairs Channel 1 AP below it—and the downstairs Channel 11 AP sits ~50 feet north—either channel avoids heavy co-channel contention. Pick whichever shows lower neighbor utilization on a Wi-Fi scan.
        

## 5 GHz Radio Plan (Recommended: 40 MHz Non-DFS)

- **Channel Width:** **40 MHz** on all four APs.
    
- **Transmit Power:** **Medium** (adjust to **High** only on APs with coverage gaps).
    
- **Expected Speeds (UAP-AC-PRO 3x3 Wi-Fi 5):** Up to **600 Mbps** PHY link rate (400 Mbps on 2x2 clients), yielding **~200–350 Mbps** real-world throughput per client.
    
- **Channel Assignments (U.S. Non-DFS):**
    
    - **Ch 36** _(bonds 36 + 40, U-NII-1)_ — Downstairs Zone A
        
    - **Ch 44** _(bonds 44 + 48, U-NII-1)_ — Downstairs Zone C (~50 ft north; separated from Ch 36 to minimize adjacent-channel bleed)
        
    - **Ch 149** _(bonds 149 + 153, U-NII-3)_ — Downstairs Zone B
        
    - **Ch 157** _(bonds 157 + 161, U-NII-3)_ — Upstairs (above tin ceiling; separated from Ch 149 by metal shielding)
        

## 5 GHz Alternative (80 MHz Maximum Throughput)

Use only if you want higher peak single-client speeds (**1,300 Mbps** PHY / **~350–600+ Mbps** real-world) and confirm via UniFi RF scans that local radar does not trigger DFS channel drops.

- **Ch 36** _(bonds 36–48; Non-DFS, U-NII-1)_ — Primary high-traffic downstairs AP
    
- **Ch 149** _(bonds 149–161; Non-DFS, U-NII-3)_ — Secondary high-traffic downstairs AP
    
- **Ch 52** _(bonds 52–64; DFS, U-NII-2A)_ — Upstairs AP (tin ceiling helps shield from outdoor RF/radar)
    
- **Ch 100** _(bonds 100–112; DFS, U-NII-2C)_ — Remaining downstairs AP _(avoid 116–128 due to weather radar)_
    

## UniFi Verification Checklist

- [ ] Disable **Auto Channel**, **Auto Power**, and **Nightly Channel Optimization** so manual assignments stay locked.
    
- [ ] Run an **Airtime / RF Scan** on each AP (`UniFi Devices > AP > AirView / Environment`) to verify minimal neighbor clutter.
    
- [ ] Check upstairs RSSI from the downstairs APs—aim for **-75 dBm or weaker** on shared 2.4 GHz channels to confirm clean cell isolation.