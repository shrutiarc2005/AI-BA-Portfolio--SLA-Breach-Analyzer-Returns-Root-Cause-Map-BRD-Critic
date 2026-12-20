# Returns Root-Cause Map

Maps a returns process that causes refund delays and repeat support contacts, then designs an improved flow and a root-cause table.

## Key finding
Late refunds come from a missing business rule, not slow staff. Every refund needs manual finance approval, because no value-based approval rule exists. An auto-approval rule for low-value refunds is proposed, with the threshold still to be agreed by Finance and Risk.

## Contents
- `visuals/Figure1_current_state_annotated.png`: current returns process, with the five pain points marked
- `visuals/Figure2_improved_process.png`: improved returns process
- `data/returns_dataset_simulated.csv`: 300 simulated returns with approval, scan and credit timestamps
- `data/category_orders_simulated.csv`: simulated orders by category, used for return rate
- `Project2_Returns_Root_Cause_Map_FINAL_v2.pdf`: full document, including the root-cause table, 5 Whys, validation plan and metrics

## Root-cause table

| Pain point | Root cause | Fix | Metric |
|---|---|---|---|
| Manual order verification | No auto-validation rule | Validate order and return window in the app | Approval time |
| Repeat support contacts | Warehouse and support systems are disconnected | Status updates at pickup, scan and refund | Contacts per return |
| Late refund | Finance approval for every case | Auto-approve low-value refunds | Refund cycle time |
| Wrong-size returns | Size guidance is unclear | Better size chart and fit guidance | Return rate by category |

## About the data
The returns data is **simulated**. The baseline figures in the document show how each metric is calculated. They are not measurements from a real business. Targets are left blank until real baseline data exists.

## Tools
Napkin AI · Python (pandas, reportlab)
