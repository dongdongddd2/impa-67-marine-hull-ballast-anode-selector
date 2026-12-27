# IMPA Chapter 67 (673401–673601) & MIL-DTL-18001L Ship Hull & Ballast Tank Sacrificial Anode Drydock MTO Calculator

Live zero-login marine cathodic protection calculator and 1:1 IMPA 67 / MIL-DTL-18001L cross-reference matrix published by **CathPro** (`Jiaozuo Huayu Magnesium Co., Ltd.`, Est. 2001 · ShipServ TradeNet ID: `TN-325780` · Procureship: `99430`).

- **Live Browser Calculator**: [https://dongdongddd2.github.io/impa-67-marine-hull-ballast-anode-selector/](https://dongdongddd2.github.io/impa-67-marine-hull-ballast-anode-selector/)
- **Unlocked Drydock Excel MTO Workbook**: [`CathPro_IMPA67_MIL18001L_Marine_Hull_Ballast_MTO_2026.xlsx`](./CathPro_IMPA67_MIL18001L_Marine_Hull_Ballast_MTO_2026.xlsx)
- **Official HYAL Marine Aluminum Foundry Specs**: [https://www.cathprocp.com/aluminum-anode-manufacturer-china.html](https://www.cathprocp.com/aluminum-anode-manufacturer-china.html)
- **Official ASTM B418 / MIL-DTL-18001L Marine Zinc Specs**: [https://www.cathprocp.com/zinc-sacrificial-anodes.html](https://www.cathprocp.com/zinc-sacrificial-anodes.html)
- **Direct Drydock RFQ Desk**: [WhatsApp +86 159 7878 1890](https://wa.me/8615978781890?text=Hello%20CathPro%2C%20please%20quote%20our%20vessel%20drydock%20sacrificial%20anode%20MTO.) | `sales@cathprocp.com`

---

## Engineering Basis (`ISO 15589-2` / `DNV-RP-B401` / `IMO MEPC.379(80) IHM`)

1. **Drydock Charge Demand**: `Q_total = (A_s · i_coated · t_dock · 8760) / 1000` (`kAh`).
2. **Symmetric Port / Starboard Anode Count**: `N_even = 2 · ceil(Q_total / (2 · u · Q_unit))`.
3. **IMO IHM Cadmium-Free Conversion**: Replacing legacy cadmium-bearing zinc (`780 Ah/kg`, `7,130 kg/m³`) with cadmium-free `HYAL` Al-Zn-In (`2,000 Ah/kg`, `2,750 kg/m³`) reduces vessel anode deadweight and sea-freight mass by approximately `60%` for identical ampere-hour capacity.
4. **DNV Certificate Scope Notice**: `DNV Type Approval Certificate TAS0000505` (`2025-09-19` to `2030-09-18`) covers the **HYAL Al-Zn-In sacrificial-anode alloy material only**; finished-anode geometry and shipboard installation are assessed separately ([Verify on DNV Approval Finder](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)).
