## System Status — 2026-05-14T15:28:02Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.70  drawdown=-0.00%  positions=3  open_orders=1
**Trade Plan:** trade_plan-20260514T152756-a1cc9ba9  approved=False
**Dry-run gates:** PASS  failed=[]

**Blocking Issues:**
- Open duplicate orders for planned symbols: ['EQIX']

**Warnings:**
- 40 wide-spread symbols (['AMT', 'APD', 'AXP', 'BA', 'BLK', 'CAT', 'COST', 'CVX', 'DIS', 'DUK', 'ECL', 'EOG', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MS', 'NEE', 'ORCL', 'PG', 'PLD', 'PM', 'RTX', 'SHW', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Cancel or wait for existing open orders to settle before re-running

---
## System Status — 2026-05-14T15:29:43Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.69  drawdown=-0.00%  positions=3  open_orders=1
**Trade Plan:** trade_plan-20260514T152756-a1cc9ba9  approved=False
**Dry-run gates:** FAIL  failed=['NO_DUPLICATE_OPEN_ORDERS']

**Blocking Issues:**
- Open duplicate orders for planned symbols: ['EQIX']
- Execution gates: unexpected failures: ['NO_DUPLICATE_OPEN_ORDERS']

**Warnings:**
- 36 wide-spread symbols (['ABBV', 'ADBE', 'AMGN', 'AMT', 'APD', 'AXP', 'BA', 'BLK', 'COST', 'CRM', 'CVX', 'DE', 'ECL', 'EOG', 'GS', 'HD', 'HON', 'ISRG', 'JNJ', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MS', 'ORCL', 'PG', 'PM', 'RTX', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Cancel or wait for existing open orders to settle before re-running
- [ ] Investigate gate failures: ['NO_DUPLICATE_OPEN_ORDERS']

---
## System Status — 2026-05-14T17:45:26Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.43  drawdown=-0.00%  positions=4  open_orders=1
**Trade Plan:** trade_plan-20260514T174516-ddb701fd  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 37 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMGN', 'APD', 'AXP', 'BA', 'BKNG', 'CAT', 'COP', 'COST', 'CVX', 'DE', 'DIS', 'ECL', 'FCX', 'GS', 'HON', 'INTU', 'ISRG', 'LLY', 'LOW', 'MA', 'MCD', 'MS', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SHW', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS']) — SPREAD_NOT_TOO_WIDE may block execution
- Daily order limit reached: 6 orders today (max_total_paper_orders_per_day=3)
- Per-symbol daily order limits reached: ['EQIX(count=4,limit=1)', 'JNJ(count=1,limit=1)', 'WMT(count=1,limit=1)']

**Required Operator Actions:**
- [ ] Daily order limits hit — churn guard will block new orders until tomorrow

---
## System Status — 2026-05-14T18:08:57Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.14  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260514T180756-fc25ae26  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 28 wide-spread symbols (['ABBV', 'ADBE', 'AMD', 'AMGN', 'AMT', 'APD', 'CAT', 'COST', 'DE', 'ECL', 'EOG', 'GE', 'HON', 'ISRG', 'JPM', 'LIN', 'LLY', 'LOW', 'MCD', 'MS', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'TMUS', 'UNP', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Daily order limit reached: 11 orders today (max_total_paper_orders_per_day=3)
- Per-symbol daily order limits reached: ['EQIX(count=7,limit=1)', 'JNJ(count=2,limit=1)', 'WMT(count=2,limit=1)']

**Required Operator Actions:**
- [ ] Daily order limits hit — churn guard will block new orders until tomorrow

---
## System Status — 2026-05-14T22:18:59Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.93  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260514T214947-b0ee5f7f  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 44 wide-spread symbols (['AAPL', 'ABBV', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DIS', 'DUK', 'EOG', 'EQIX', 'GE', 'HON', 'INTU', 'LLY', 'LOW', 'META', 'MRK', 'MSFT', 'NEE', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'TMUS', 'UNH', 'UPS', 'WELL', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution
- Daily order limit reached: 11 orders today (max_total_paper_orders_per_day=3)
- Per-symbol daily order limits reached: ['EQIX(count=7,limit=1)', 'JNJ(count=2,limit=1)', 'WMT(count=2,limit=1)']

**Required Operator Actions:**
- [ ] Daily order limits hit — churn guard will block new orders until tomorrow

---
## System Status — 2026-05-15T22:09:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.26  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260515T214104-7822211e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 45 wide-spread symbols (['ABBV', 'ADBE', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COP', 'COST', 'CSCO', 'CVX', 'DIS', 'DUK', 'EOG', 'FCX', 'HD', 'HON', 'INTU', 'JNJ', 'KO', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'NEE', 'NKE', 'NVDA', 'ORCL', 'PLD', 'SBUX', 'SHW', 'SRE', 'TMO', 'UNH', 'UPS', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-18T22:12:09Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.42  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260518T215059-e7e56c9f  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMZN', 'APD', 'AXP', 'BA', 'BAC', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'ECL', 'EOG', 'FCX', 'GE', 'HON', 'INTU', 'ISRG', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PEP', 'PLD', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-19T22:23:47Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.35  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260519T220014-e0847b4b  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 55 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMGN', 'APD', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'CL', 'COP', 'COST', 'CSCO', 'CVX', 'DE', 'DIS', 'ECL', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'MA', 'MDLZ', 'META', 'MRK', 'MS', 'NEE', 'NFLX', 'NVDA', 'ORCL', 'PEP', 'PG', 'PLD', 'SBUX', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-20T22:42:29Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.44  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260520T221523-26202569  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 49 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BAC', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'CSCO', 'DUK', 'EOG', 'EQIX', 'GE', 'GS', 'HD', 'INTU', 'ISRG', 'KO', 'LLY', 'LMT', 'MDLZ', 'META', 'MS', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SO', 'SRE', 'TMO', 'UNH', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-21T22:39:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.34  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260521T220533-65e68056  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'APD', 'AXP', 'BA', 'BKNG', 'BLK', 'CAT', 'CL', 'COST', 'CRM', 'DE', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GS', 'INTU', 'ISRG', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MSFT', 'NEE', 'NFLX', 'NKE', 'ORCL', 'PEP', 'PG', 'RTX', 'SBUX', 'SHW', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-22T22:16:17Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.22  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260522T215148-d536c070  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 59 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'BLK', 'CL', 'CMCSA', 'CRM', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'ORCL', 'PLD', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-25T22:16:04Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.29  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260525T215050-9fe086a0  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 59 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'BLK', 'CL', 'CMCSA', 'CRM', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'ORCL', 'PLD', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-26T22:38:07Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,797.01  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260526T221152-f5a3f47e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'GE', 'GOOGL', 'INTU', 'ISRG', 'JNJ', 'LLY', 'LMT', 'LOW', 'MCD', 'META', 'MRK', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMUS', 'UNP', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-27T22:49:51Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.58  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260527T222228-34add6a2  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABT', 'ADBE', 'AMD', 'AMGN', 'AMZN', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MDLZ', 'META', 'MRK', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PG', 'RTX', 'SLB', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-28T22:47:50Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,795.89  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260528T222134-2790195b  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 55 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'ECL', 'EOG', 'FCX', 'GS', 'INTU', 'ISRG', 'KO', 'LIN', 'LLY', 'LMT', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NVDA', 'ORCL', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-05-29T22:41:49Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,792.28  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260529T221830-a6bd11cf  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 48 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AVGO', 'BA', 'BAC', 'BKNG', 'CL', 'CMCSA', 'COP', 'COST', 'DUK', 'EOG', 'FCX', 'GE', 'GOOGL', 'INTU', 'JNJ', 'JPM', 'KO', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NVDA', 'O', 'ORCL', 'PLD', 'PM', 'RTX', 'SBUX', 'SO', 'SRE', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-01T23:07:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,788.80  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260601T225035-7f1f2e01  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 57 wide-spread symbols (['ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'BA', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'GE', 'GS', 'HD', 'INTU', 'JNJ', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'META', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'UNH', 'UNP', 'UPS', 'V', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-02T23:07:14Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,789.55  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260602T225104-87aaea10  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS', 'RISK_LIMITS_RESPECTED']

**Blocking Issues:**
- Execution gates: hard failures: ['RISK_LIMITS_RESPECTED']

**Warnings:**
- 53 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AXP', 'BA', 'BAC', 'BLK', 'CAT', 'CL', 'COST', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'GOOGL', 'HON', 'INTU', 'ISRG', 'JNJ', 'LIN', 'LOW', 'MDLZ', 'META', 'MRK', 'MS', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'UNP', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Fix hard gate failures before any execution: ['RISK_LIMITS_RESPECTED']

---
## System Status — 2026-06-03T23:11:19Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,792.69  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260603T225309-f5f975f1  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS', 'RISK_LIMITS_RESPECTED']

**Blocking Issues:**
- Execution gates: hard failures: ['RISK_LIMITS_RESPECTED']

**Warnings:**
- 53 wide-spread symbols (['ABT', 'AEP', 'AMGN', 'AMT', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'COP', 'COST', 'CSCO', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'HD', 'INTU', 'JNJ', 'JPM', 'LIN', 'LLY', 'LOW', 'MA', 'MDLZ', 'META', 'MRK', 'MS', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Fix hard gate failures before any execution: ['RISK_LIMITS_RESPECTED']

---
## System Status — 2026-06-04T22:42:00Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,795.75  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260604T221132-a5501470  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AMGN', 'AMZN', 'APD', 'AVGO', 'BA', 'BKNG', 'CAT', 'CL', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'HD', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'NEE', 'NKE', 'NVDA', 'ORCL', 'PLD', 'SBUX', 'SO', 'SRE', 'TMUS', 'TSLA', 'UNP', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-05T22:22:39Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.70  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260605T220550-ed452261  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 47 wide-spread symbols (['ABBV', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'BA', 'BAC', 'BKNG', 'BLK', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'DIS', 'ECL', 'EOG', 'GE', 'GOOGL', 'GS', 'INTU', 'JPM', 'KO', 'LOW', 'META', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'PEP', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMUS', 'TSLA', 'UPS', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-08T22:46:09Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,794.78  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260608T221512-6e5e2f60  approved=False
**Dry-run gates:** FAIL  failed=['RISK_LIMITS_RESPECTED']

**Blocking Issues:**
- Execution gates: hard failures: ['RISK_LIMITS_RESPECTED']

**Warnings:**
- 60 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AXP', 'BKNG', 'BLK', 'CL', 'CMCSA', 'COP', 'COST', 'CVX', 'DE', 'DIS', 'DUK', 'EQIX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LIN', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'SBUX', 'SLB', 'SO', 'SPY', 'SRE', 'TMUS', 'TSLA', 'UNP', 'UPS', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Fix hard gate failures before any execution: ['RISK_LIMITS_RESPECTED']

---
## System Status — 2026-06-09T22:46:05Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.79  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260609T221409-465d6d04  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AMGN', 'AMZN', 'AXP', 'BA', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'GE', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LMT', 'MCD', 'META', 'MRK', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'SPY', 'TSLA', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-10T22:56:07Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.23  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260610T223055-8fd8c448  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['ABBV', 'ABT', 'AMD', 'AMGN', 'AMT', 'AVGO', 'AXP', 'BA', 'BAC', 'BLK', 'CAT', 'CL', 'COST', 'CRM', 'CSCO', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'KO', 'LIN', 'LLY', 'LMT', 'MA', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SRE', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-11T22:56:16Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.37  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260611T222815-13077acf  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 45 wide-spread symbols (['ABBV', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'CAT', 'CMCSA', 'COP', 'COST', 'CRM', 'DE', 'ECL', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'LLY', 'MA', 'MDLZ', 'MS', 'MSFT', 'NEE', 'NFLX', 'ORCL', 'PLD', 'RTX', 'SBUX', 'SHW', 'SO', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-12T22:43:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.13  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260612T221433-ee2be16e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['AAPL', 'ABT', 'AEP', 'AMD', 'AMGN', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'COP', 'COST', 'CVX', 'DIS', 'ECL', 'EOG', 'EQIX', 'GE', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LLY', 'LMT', 'LOW', 'MCD', 'META', 'MRK', 'MS', 'NEE', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SO', 'SPY', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-15T23:07:49Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.08  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260615T225020-7870d4cc  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABBV', 'AMD', 'AMGN', 'AMZN', 'AVGO', 'AXP', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'GE', 'GS', 'HD', 'HON', 'INTU', 'KO', 'LIN', 'LLY', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NVDA', 'O', 'ORCL', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-16T22:57:12Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.91  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260616T223523-aac6ff24  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABBV', 'ADBE', 'AEP', 'AMD', 'AVGO', 'AXP', 'BAC', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NVDA', 'ORCL', 'PEP', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'TMO', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-17T22:51:38Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,797.47  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260617T222605-fc02b41c  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AVGO', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CSCO', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JPM', 'KO', 'LIN', 'LLY', 'MA', 'MDLZ', 'MRK', 'MS', 'NVDA', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMUS', 'TSLA', 'UNP', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-18T23:02:31Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.15  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260618T223320-58ad17c2  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMT', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CMCSA', 'COST', 'CVX', 'DE', 'DIS', 'DUK', 'EOG', 'GE', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'KO', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'NEE', 'NKE', 'NVDA', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-19T22:12:28Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.24  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260619T214923-006f0e6c  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMT', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CMCSA', 'COST', 'CVX', 'DE', 'DIS', 'DUK', 'EOG', 'GE', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'KO', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'NEE', 'NKE', 'NVDA', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-22T22:53:36Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.47  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260622T222533-51c70f9f  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 49 wide-spread symbols (['ABBV', 'ADBE', 'AEP', 'AMT', 'APD', 'AVGO', 'AXP', 'BA', 'BLK', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CVX', 'DUK', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'KO', 'LIN', 'LLY', 'LMT', 'MA', 'MCD', 'MDLZ', 'META', 'MSFT', 'NEE', 'NVDA', 'O', 'ORCL', 'PG', 'RTX', 'SHW', 'SLB', 'SRE', 'TMO', 'TSLA', 'UNH', 'UPS', 'WELL', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-23T22:21:38Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.38  drawdown=0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260623T220424-c1b61181  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABT', 'AMD', 'AMT', 'AMZN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'ISRG', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'O', 'PG', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SRE', 'TMUS', 'UNP', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-24T22:37:43Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.81  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260624T220053-1d9ba5e1  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'BA', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LMT', 'MA', 'MCD', 'MDLZ', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'RTX', 'SBUX', 'SHW', 'SLB', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-25T22:42:36Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.86  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260625T221020-b39e9ac0  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 61 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'ISRG', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'TMO', 'TMUS', 'UNP', 'UPS', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-26T22:22:15Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,806.31  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260626T215150-fad49b07  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 51 wide-spread symbols (['ABBV', 'ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AXP', 'BAC', 'BLK', 'CAT', 'CL', 'COP', 'CRM', 'CSCO', 'DE', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GS', 'INTU', 'ISRG', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'NEE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TSLA', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-29T22:18:28Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,806.81  drawdown=0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260629T215910-86afd73d  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 59 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMGN', 'AVGO', 'AXP', 'BA', 'BAC', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'MA', 'MCD', 'MDLZ', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMO', 'TSLA', 'UNP', 'UPS', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-06-30T22:36:29Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.14  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260630T220350-6225e7ec  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CMCSA', 'COP', 'COST', 'CRM', 'CVX', 'DIS', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'INTU', 'KO', 'LLY', 'LOW', 'MA', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-01T22:38:22Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.30  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260701T220738-ea134a4e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 45 wide-spread symbols (['ABT', 'AMT', 'AMZN', 'AXP', 'BA', 'BKNG', 'CAT', 'COP', 'CVX', 'DE', 'DUK', 'ECL', 'EQIX', 'GE', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JPM', 'LIN', 'LMT', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NVDA', 'O', 'ORCL', 'PG', 'PLD', 'RTX', 'SHW', 'SLB', 'SO', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-02T22:17:02Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.08  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260702T214902-9a75395b  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['AAPL', 'ABBV', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COP', 'CRM', 'CVX', 'DIS', 'EOG', 'GE', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'LLY', 'LMT', 'MA', 'MCD', 'MDLZ', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'TSLA', 'UNH', 'UNP', 'UPS', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-03T22:14:17Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.52  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260703T214437-e4bef21e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['AAPL', 'ABBV', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COP', 'CRM', 'CVX', 'DIS', 'EOG', 'GE', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'LLY', 'LMT', 'MA', 'MCD', 'MDLZ', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'TSLA', 'UNH', 'UNP', 'UPS', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-06T22:33:54Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.03  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260706T220253-ce45bb34  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 59 wide-spread symbols (['AAPL', 'ABBV', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LMT', 'LOW', 'MA', 'MRK', 'MS', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'UNP', 'UPS', 'V', 'WELL', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-07T22:20:39Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.00  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260707T220014-6ee6690d  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMGN', 'AMZN', 'AVGO', 'BA', 'BAC', 'BKNG', 'CMCSA', 'COP', 'COST', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JPM', 'KO', 'LLY', 'LMT', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MSFT', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PM', 'RTX', 'SBUX', 'SHW', 'SPY', 'TMUS', 'UPS', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-08T22:15:07Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.16  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260708T214745-3d7f3bc6  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 66 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AEP', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'ECL', 'FCX', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-09T22:41:52Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.66  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260709T220739-718a7acd  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMZN', 'AXP', 'BA', 'BAC', 'CL', 'COP', 'COST', 'CRM', 'CVX', 'DIS', 'DUK', 'EOG', 'FCX', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'JNJ', 'LIN', 'LLY', 'LOW', 'MCD', 'META', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-10T22:13:40Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.41  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260710T214049-1f07822a  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 47 wide-spread symbols (['ABBV', 'ABT', 'AEP', 'AMT', 'AMZN', 'APD', 'AXP', 'BA', 'BKNG', 'CL', 'COP', 'COST', 'CRM', 'DE', 'DIS', 'DUK', 'EQIX', 'FCX', 'GOOGL', 'HD', 'INTU', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'NEE', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'SLB', 'SRE', 'UNH', 'UPS', 'V', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-13T22:05:48Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.25  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260713T213511-db1f9cf1  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['ABT', 'AMD', 'AMT', 'AMZN', 'APD', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'FCX', 'GS', 'HON', 'INTU', 'JNJ', 'LIN', 'LLY', 'MA', 'MDLZ', 'MRK', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SO', 'SPY', 'SRE', 'TSLA', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-14T22:09:57Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.73  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260714T213713-a62850ed  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 45 wide-spread symbols (['AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BLK', 'CAT', 'CL', 'COST', 'DE', 'EQIX', 'FCX', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LMT', 'LOW', 'MA', 'MCD', 'MRK', 'NEE', 'NFLX', 'NVDA', 'O', 'PM', 'RTX', 'SHW', 'SLB', 'SPY', 'SRE', 'TMO', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-15T22:10:33Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,797.40  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260715T213807-2fa8b047  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABT', 'AEP', 'AMD', 'AMGN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LLY', 'LOW', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'UNH', 'UPS', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-16T22:12:52Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.76  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260716T214447-b201047b  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['ABT', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'CMCSA', 'COP', 'COST', 'CSCO', 'CVX', 'DIS', 'EOG', 'EQIX', 'FCX', 'GE', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LLY', 'LOW', 'MA', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'O', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'TMUS', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-17T22:03:44Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.48  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260717T213215-7f950558  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 61 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'APD', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'CAT', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'EOG', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'META', 'MRK', 'MSFT', 'NEE', 'NKE', 'NVDA', 'O', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-20T22:10:45Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.50  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260720T214822-76ea9492  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 49 wide-spread symbols (['AAPL', 'ADBE', 'AEP', 'AMD', 'AMT', 'AMZN', 'APD', 'BA', 'BKNG', 'CAT', 'CMCSA', 'COP', 'COST', 'CRM', 'CVX', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'NKE', 'NVDA', 'O', 'PEP', 'PLD', 'RTX', 'SLB', 'SPY', 'TMO', 'UNH', 'UPS', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-21T22:10:27Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.40  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260721T214528-45e9c078  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 51 wide-spread symbols (['AAPL', 'ABBV', 'AEP', 'AMD', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'COP', 'CRM', 'CVX', 'DIS', 'DUK', 'EOG', 'EQIX', 'GE', 'GS', 'HON', 'JNJ', 'JPM', 'LIN', 'LLY', 'LOW', 'MCD', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SO', 'SRE', 'TMUS', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-22T22:14:14Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.81  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260722T214328-0b021f40  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 59 wide-spread symbols (['ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CL', 'CMCSA', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'WELL', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-23T22:11:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.88  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260723T214127-c001095d  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AEP', 'AMT', 'AMZN', 'APD', 'AVGO', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LLY', 'LOW', 'MRK', 'MSFT', 'NEE', 'NFLX', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'RTX', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-24T22:15:35Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,809.09  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260724T214441-9712f160  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 55 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CVX', 'DIS', 'ECL', 'GE', 'GS', 'HD', 'HON', 'INTU', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'MA', 'MCD', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'O', 'ORCL', 'PEP', 'RTX', 'SBUX', 'SHW', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-27T22:15:21Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,808.50  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260727T214713-d4331e7f  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 61 wide-spread symbols (['ABT', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LLY', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NFLX', 'NKE', 'O', 'ORCL', 'PEP', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-28T22:14:40Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,807.38  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260728T214618-b319f24b  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BAC', 'CL', 'CMCSA', 'COST', 'CRM', 'CVX', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SLB', 'SO', 'SRE', 'UNH', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-29T22:09:30Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,806.40  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260729T213526-b702a279  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 46 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'APD', 'AVGO', 'AXP', 'BAC', 'BKNG', 'COP', 'CRM', 'CSCO', 'CVX', 'DE', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'JNJ', 'KO', 'LLY', 'MA', 'MCD', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'ORCL', 'PEP', 'PM', 'RTX', 'SRE', 'TMUS', 'UNH', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-30T22:16:45Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.04  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260730T214836-8be6182c  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABBV', 'ADBE', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BLK', 'CL', 'CMCSA', 'COP', 'CSCO', 'CVX', 'DIS', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'HD', 'HON', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'MA', 'MCD', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'ORCL', 'PEP', 'PG', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-07-31T22:13:49Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.75  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260731T214541-5696d4c8  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 58 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'GS', 'HD', 'HON', 'ISRG', 'JNJ', 'LIN', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'NEE', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PEP', 'RTX', 'SBUX', 'SHW', 'SLB', 'SPY', 'SRE', 'TMO', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-03T22:15:31Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.93  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260803T214735-38c74380  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AXP', 'BAC', 'BKNG', 'CAT', 'COP', 'COST', 'CRM', 'CVX', 'DIS', 'DUK', 'ECL', 'EOG', 'FCX', 'GE', 'GS', 'HD', 'HON', 'JNJ', 'JPM', 'KO', 'LIN', 'LMT', 'LOW', 'MA', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PM', 'RTX', 'SBUX', 'SLB', 'SRE', 'TMO', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-04T22:20:20Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.95  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260804T215450-55919d87  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMT', 'APD', 'AXP', 'BA', 'BAC', 'BLK', 'CL', 'CRM', 'CSCO', 'CVX', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'ISRG', 'JNJ', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MRK', 'MS', 'MSFT', 'PEP', 'PG', 'RTX', 'SBUX', 'SHW', 'SLB', 'SPY', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-05T22:18:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.40  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260805T215435-99dc27ec  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 57 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CMCSA', 'COP', 'COST', 'CRM', 'CVX', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MS', 'MSFT', 'NEE', 'NKE', 'ORCL', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SPY', 'TMO', 'TSLA', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-07T01:01:52Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.54  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260807T005841-c0e6aa6c  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 55 wide-spread symbols (['ABBV', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CSCO', 'DE', 'EQIX', 'FCX', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MRK', 'MSFT', 'NFLX', 'NKE', 'ORCL', 'PG', 'PLD', 'RTX', 'SBUX', 'SLB', 'SO', 'SPY', 'SRE', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-07T21:51:55Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.96  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260807T212138-53c1622b  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 61 wide-spread symbols (['ABBV', 'ABT', 'AEP', 'AMD', 'AMT', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LLY', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'NEE', 'NFLX', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-10T21:54:56Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.17  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260810T212525-b6a3eb55  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 51 wide-spread symbols (['AAPL', 'ADBE', 'AEP', 'AMGN', 'AMT', 'AMZN', 'AXP', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CVX', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'HD', 'HON', 'ISRG', 'JNJ', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MSFT', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'RTX', 'SHW', 'SO', 'SPY', 'SRE', 'TMO', 'TSLA', 'UNP', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-11T21:59:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.91  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260811T212811-a6cea583  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 44 wide-spread symbols (['ADBE', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BLK', 'CAT', 'CMCSA', 'COP', 'COST', 'CRM', 'DE', 'DIS', 'DUK', 'FCX', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LLY', 'LOW', 'MCD', 'META', 'MRK', 'NEE', 'NFLX', 'NKE', 'ORCL', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'SRE', 'UNH', 'UNP', 'V', 'WELL', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-12T21:58:48Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,807.25  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260812T212713-2ebaf16b  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 56 wide-spread symbols (['ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BKNG', 'CL', 'CMCSA', 'COP', 'CRM', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'MA', 'MCD', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'PEP', 'PG', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-13T21:58:12Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,808.26  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260813T212818-dc28cc15  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 58 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'NEE', 'NFLX', 'NKE', 'PLD', 'PM', 'RTX', 'SHW', 'SLB', 'SO', 'SRE', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-14T21:36:42Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,810.20  drawdown=0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260814T210200-ff806598  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 44 wide-spread symbols (['ABBV', 'ABT', 'AEP', 'AMD', 'AVGO', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COST', 'CRM', 'CSCO', 'DUK', 'EOG', 'EQIX', 'FCX', 'GOOGL', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LIN', 'LMT', 'MA', 'MCD', 'MDLZ', 'MS', 'O', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SLB', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UPS', 'V', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-17T21:36:27Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,809.16  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260817T210157-a441ee85  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 52 wide-spread symbols (['ABBV', 'ADBE', 'AEP', 'AMD', 'AMZN', 'AVGO', 'AXP', 'BAC', 'BLK', 'CL', 'COST', 'CRM', 'CVX', 'DE', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JPM', 'LIN', 'LMT', 'LOW', 'MCD', 'MDLZ', 'MRK', 'MS', 'NEE', 'NFLX', 'O', 'PEP', 'PLD', 'RTX', 'SBUX', 'SHW', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-18T21:34:57Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,812.13  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260818T205937-318c8555  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 51 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'APD', 'AVGO', 'BAC', 'CAT', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GS', 'HON', 'INTU', 'JNJ', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MS', 'NEE', 'NFLX', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SO', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'V', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-19T21:36:18Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,811.84  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260819T210116-0063b047  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 50 wide-spread symbols (['ABBV', 'ABT', 'AMD', 'AMGN', 'AMZN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'ECL', 'EOG', 'EQIX', 'GE', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'MCD', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NEE', 'NKE', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SO', 'SRE', 'TMUS', 'TSLA', 'V', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-20T21:38:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,806.84  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260820T210310-e8f1b104  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 50 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMZN', 'AXP', 'BA', 'BAC', 'BLK', 'CAT', 'CMCSA', 'COST', 'CSCO', 'CVX', 'DE', 'DUK', 'EOG', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'MRK', 'MS', 'NKE', 'NVDA', 'O', 'ORCL', 'PG', 'PLD', 'RTX', 'SBUX', 'SRE', 'TMO', 'TMUS', 'UNP', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-21T21:35:09Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.19  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260821T205935-a41ed7d2  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 56 wide-spread symbols (['AAPL', 'ABBV', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMZN', 'APD', 'BA', 'BAC', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CVX', 'DE', 'DIS', 'ECL', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LMT', 'MA', 'MDLZ', 'META', 'MRK', 'MS', 'NKE', 'NVDA', 'O', 'ORCL', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-24T21:40:40Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,807.18  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260824T210425-4e6f50ba  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 52 wide-spread symbols (['AAPL', 'ABT', 'AMGN', 'AMZN', 'APD', 'AXP', 'BA', 'BKNG', 'BLK', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DUK', 'EOG', 'FCX', 'GE', 'GS', 'HD', 'ISRG', 'KO', 'LIN', 'LMT', 'LOW', 'MA', 'MCD', 'MRK', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SO', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-25T21:39:18Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,808.43  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260825T210156-d632b536  approved=False
**Dry-run gates:** PASS  failed=[]

**Warnings:**
- 53 wide-spread symbols (['AAPL', 'ADBE', 'AEP', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BLK', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'GOOGL', 'GS', 'HD', 'HON', 'JNJ', 'LIN', 'LLY', 'LMT', 'MA', 'MDLZ', 'META', 'MS', 'MSFT', 'NFLX', 'O', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SO', 'TMO', 'TSLA', 'UNP', 'UPS', 'V', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-27T00:45:40Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,807.81  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260827T000532-f8b9ad1a  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 48 wide-spread symbols (['ABBV', 'ABT', 'AMGN', 'AMT', 'AMZN', 'BKNG', 'BLK', 'CAT', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'EOG', 'EQIX', 'FCX', 'GE', 'GS', 'HON', 'INTU', 'ISRG', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MS', 'NEE', 'NVDA', 'PG', 'PLD', 'SBUX', 'SHW', 'SLB', 'SO', 'TMO', 'TMUS', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-28T05:20:53Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,805.47  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260828T042842-7b9b3854  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 47 wide-spread symbols (['ABT', 'ADBE', 'AEP', 'AMGN', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'CAT', 'CMCSA', 'COST', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'EQIX', 'GOOGL', 'GS', 'HON', 'KO', 'LIN', 'LOW', 'MA', 'MCD', 'META', 'MRK', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PG', 'PLD', 'PM', 'SLB', 'SO', 'SRE', 'TMO', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-08-29T03:09:01Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.01  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260829T025503-33ec7b78  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 57 wide-spread symbols (['ABBV', 'AMGN', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CSCO', 'CVX', 'ECL', 'EOG', 'EQIX', 'FCX', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'META', 'MS', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'UNH', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-01T00:35:13Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.06  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260901T000453-c06b5548  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 58 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'CL', 'CMCSA', 'COP', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'JNJ', 'KO', 'LIN', 'LMT', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NKE', 'NVDA', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SO', 'TMO', 'UNH', 'UNP', 'UPS', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-01T23:16:11Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.95  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260901T224934-f44920e5  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 48 wide-spread symbols (['ABBV', 'ADBE', 'AMZN', 'APD', 'AVGO', 'AXP', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DUK', 'EOG', 'EQIX', 'GE', 'GS', 'HON', 'ISRG', 'JPM', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MCD', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'O', 'PEP', 'PG', 'PM', 'SBUX', 'SLB', 'TMUS', 'UNP', 'UPS', 'V', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-02T23:16:55Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.28  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260902T225103-5b615d85  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ADBE', 'AEP', 'AMGN', 'AMT', 'BA', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COST', 'DE', 'DUK', 'ECL', 'EOG', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'O', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TSLA', 'UNP', 'UPS', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-03T23:15:00Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,808.41  drawdown=-0.00%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260903T224901-12f58549  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMGN', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'META', 'MRK', 'MS', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PM', 'RTX', 'SBUX', 'SHW', 'SO', 'SRE', 'TSLA', 'UNH', 'UNP', 'UPS', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-04T23:01:09Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,805.89  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260904T223158-56948679  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMGN', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COP', 'COST', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'JNJ', 'JPM', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'META', 'MRK', 'MSFT', 'NFLX', 'O', 'ORCL', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SLB', 'SRE', 'TMUS', 'TSLA', 'UNP', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-07T23:28:11Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,805.88  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260907T225944-4f951f95  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMGN', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'COP', 'COST', 'CSCO', 'CVX', 'DE', 'DUK', 'ECL', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'JNJ', 'JPM', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'META', 'MRK', 'MSFT', 'NFLX', 'O', 'ORCL', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SLB', 'SRE', 'TMUS', 'TSLA', 'UNP', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-08T23:21:10Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.01  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260908T225831-afb42890  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AMD', 'AMT', 'AMZN', 'AXP', 'BAC', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EQIX', 'FCX', 'GS', 'HD', 'INTU', 'JNJ', 'JPM', 'LIN', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MSFT', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PLD', 'SBUX', 'SLB', 'SO', 'SRE', 'TMO', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-09T23:11:34Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.29  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260909T224553-e2080919  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMZN', 'APD', 'AVGO', 'BAC', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COP', 'CSCO', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'FCX', 'GE', 'HD', 'HON', 'INTU', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'MS', 'MSFT', 'NEE', 'NKE', 'PEP', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'SO', 'SRE', 'UNH', 'UNP', 'UPS', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-10T23:07:06Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.29  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260910T224630-9583d9e7  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABT', 'AEP', 'AMGN', 'APD', 'AVGO', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'CRM', 'CSCO', 'CVX', 'DE', 'DIS', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'JNJ', 'JPM', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'MSFT', 'NEE', 'NFLX', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SLB', 'SO', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-11T23:13:04Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.29  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260911T224738-9ab7f049  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 45 wide-spread symbols (['ABBV', 'AEP', 'AMGN', 'AMT', 'AMZN', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'DIS', 'DUK', 'EOG', 'EQIX', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'JNJ', 'LLY', 'LMT', 'LOW', 'MA', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SLB', 'SO', 'TMO', 'TMUS', 'UNH', 'UNP', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-14T23:50:59Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.16  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260914T232845-5adcb3eb  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'APD', 'AXP', 'BAC', 'BKNG', 'BLK', 'CL', 'COP', 'CSCO', 'CVX', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'ISRG', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MS', 'MSFT', 'NEE', 'NFLX', 'NKE', 'O', 'PEP', 'PG', 'SBUX', 'SHW', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-15T23:31:00Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.65  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260915T231048-e3a1fc2c  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 55 wide-spread symbols (['AAPL', 'ABBV', 'ADBE', 'AEP', 'AMD', 'AMGN', 'AMT', 'AMZN', 'AVGO', 'BAC', 'BKNG', 'BLK', 'CL', 'COP', 'COST', 'CRM', 'CVX', 'DE', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'INTU', 'KO', 'LIN', 'LLY', 'LMT', 'MCD', 'MDLZ', 'META', 'MRK', 'NVDA', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'RTX', 'SLB', 'SO', 'SRE', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-16T23:37:53Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.44  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260916T231517-4be69baa  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 43 wide-spread symbols (['ABT', 'ADBE', 'AEP', 'AMGN', 'AMT', 'AVGO', 'AXP', 'BA', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COP', 'CVX', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MS', 'NEE', 'NFLX', 'NVDA', 'O', 'RTX', 'SBUX', 'SHW', 'SLB', 'SPY', 'TMO', 'UPS', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-17T23:31:51Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,802.62  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260917T230607-dec73660  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 56 wide-spread symbols (['AAPL', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMZN', 'AVGO', 'BA', 'BAC', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'CVX', 'DE', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'KO', 'LIN', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'MS', 'NFLX', 'NVDA', 'O', 'ORCL', 'PEP', 'PG', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TSLA', 'UNH', 'UNP', 'V', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-18T23:15:39Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.88  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260918T224927-db28027a  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 48 wide-spread symbols (['ADBE', 'AMD', 'AMT', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'CVX', 'DE', 'DIS', 'EOG', 'EQIX', 'FCX', 'GOOGL', 'HD', 'INTU', 'ISRG', 'JPM', 'LIN', 'LLY', 'LOW', 'MSFT', 'NFLX', 'O', 'ORCL', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'TMO', 'TSLA', 'UNH', 'UPS', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-22T00:02:54Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,805.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260921T233810-95b00a59  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 50 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'APD', 'AXP', 'BKNG', 'BLK', 'CAT', 'CL', 'COP', 'CRM', 'CSCO', 'CVX', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'HD', 'INTU', 'JPM', 'KO', 'LIN', 'LMT', 'LOW', 'MDLZ', 'MS', 'MSFT', 'NFLX', 'NKE', 'NVDA', 'ORCL', 'PEP', 'PG', 'RTX', 'SBUX', 'SHW', 'SLB', 'SRE', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-22T23:35:08Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,806.50  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260922T231605-b280846a  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 52 wide-spread symbols (['AAPL', 'AEP', 'AMGN', 'AVGO', 'AXP', 'BAC', 'BKNG', 'BLK', 'CAT', 'CMCSA', 'COP', 'CSCO', 'CVX', 'DE', 'DIS', 'EOG', 'EQIX', 'GE', 'GOOGL', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NKE', 'O', 'PEP', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'V', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-23T23:38:37Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.62  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260923T230913-2812f50e  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['AAPL', 'ABT', 'AEP', 'AMD', 'AMT', 'APD', 'AVGO', 'AXP', 'BAC', 'BLK', 'CL', 'CMCSA', 'COST', 'CRM', 'CVX', 'DE', 'DIS', 'EOG', 'FCX', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LLY', 'LOW', 'MCD', 'MDLZ', 'META', 'MSFT', 'NFLX', 'NVDA', 'O', 'ORCL', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SLB', 'SO', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'WELL', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-24T23:51:48Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,804.10  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260924T232721-df3ce3e1  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 54 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMT', 'APD', 'BA', 'BAC', 'BKNG', 'CL', 'CMCSA', 'COST', 'CSCO', 'CVX', 'DIS', 'DUK', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JPM', 'LIN', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'META', 'MS', 'MSFT', 'NEE', 'NFLX', 'ORCL', 'PEP', 'PG', 'PLD', 'RTX', 'SBUX', 'SHW', 'SLB', 'SRE', 'TMO', 'TMUS', 'TSLA', 'UNP', 'UPS', 'V', 'WELL', 'WFC']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-25T23:56:04Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.96  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260925T233311-3aa2f100  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 51 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMGN', 'AXP', 'BAC', 'BKNG', 'BLK', 'CAT', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'EQIX', 'FCX', 'GE', 'GOOGL', 'HD', 'HON', 'INTU', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'NVDA', 'O', 'PG', 'PLD', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TSLA', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-09-29T00:57:23Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,803.05  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260929T003306-c07dc424  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS', 'RISK_LIMITS_RESPECTED']

**Blocking Issues:**
- Execution gates: hard failures: ['RISK_LIMITS_RESPECTED']

**Warnings:**
- 51 wide-spread symbols (['AAPL', 'AEP', 'AMD', 'AMGN', 'AMT', 'AVGO', 'AXP', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CVX', 'DIS', 'DUK', 'EOG', 'EQIX', 'GE', 'GS', 'INTU', 'ISRG', 'JNJ', 'JPM', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NEE', 'NKE', 'O', 'PEP', 'PG', 'PM', 'RTX', 'SO', 'TMUS', 'UNH', 'UNP', 'V', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Fix hard gate failures before any execution: ['RISK_LIMITS_RESPECTED']

---
## System Status — 2026-09-30T00:22:34Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,801.04  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20260929T235730-0e071597  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 56 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'CAT', 'CL', 'COP', 'COST', 'CRM', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'GS', 'HD', 'ISRG', 'JPM', 'KO', 'LIN', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MRK', 'MS', 'MSFT', 'NFLX', 'NVDA', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'SPY', 'SRE', 'TMO', 'TMUS', 'UNP', 'UPS', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-01T00:31:10Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.83  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261001T001109-7ca70f69  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 47 wide-spread symbols (['AAPL', 'AMT', 'AMZN', 'APD', 'AXP', 'BA', 'BLK', 'CAT', 'CL', 'COST', 'CRM', 'CVX', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'HON', 'INTU', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LOW', 'MA', 'MCD', 'MDLZ', 'META', 'MS', 'NFLX', 'NVDA', 'ORCL', 'PEP', 'PG', 'PLD', 'PM', 'SHW', 'SLB', 'TMUS', 'UNP', 'V', 'WELL', 'WFC', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-02T00:43:14Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.43  drawdown=-0.02%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261002T001350-34cf8700  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 51 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CMCSA', 'COST', 'CVX', 'DE', 'ECL', 'EOG', 'EQIX', 'GE', 'GOOGL', 'HON', 'INTU', 'ISRG', 'JNJ', 'KO', 'LIN', 'LLY', 'LOW', 'MCD', 'MDLZ', 'META', 'MSFT', 'NFLX', 'O', 'ORCL', 'PG', 'PLD', 'SBUX', 'SHW', 'SLB', 'SO', 'TMO', 'UNH', 'UNP', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-03T00:26:41Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,796.67  drawdown=-0.02%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261002T235950-16067255  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 57 wide-spread symbols (['AAPL', 'ABBV', 'ADBE', 'AEP', 'AMGN', 'AMZN', 'APD', 'AXP', 'BA', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CRM', 'CSCO', 'CVX', 'DIS', 'DUK', 'ECL', 'GE', 'GOOGL', 'GS', 'HD', 'HON', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MS', 'MSFT', 'NEE', 'NFLX', 'O', 'ORCL', 'PEP', 'PM', 'RTX', 'SBUX', 'SHW', 'SLB', 'SO', 'TMO', 'TMUS', 'UNH', 'UNP', 'UPS', 'V', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-06T01:45:01Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,795.35  drawdown=-0.02%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261006T012758-fffeb333  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 48 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AEP', 'AMT', 'AMZN', 'APD', 'BA', 'BLK', 'CAT', 'CL', 'COST', 'CSCO', 'DUK', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'INTU', 'ISRG', 'JNJ', 'JPM', 'KO', 'LIN', 'LLY', 'LOW', 'MA', 'MDLZ', 'MRK', 'MS', 'NEE', 'NVDA', 'O', 'PEP', 'PG', 'PLD', 'PM', 'SBUX', 'SO', 'SRE', 'TMO', 'TMUS', 'UNH', 'UNP', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-07T00:38:35Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,799.17  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261007T000840-b31ba6f1  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 46 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'BLK', 'CMCSA', 'COP', 'COST', 'CRM', 'DE', 'ECL', 'EOG', 'FCX', 'GE', 'GS', 'HD', 'INTU', 'ISRG', 'JNJ', 'KO', 'LLY', 'LMT', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PM', 'SBUX', 'SHW', 'SO', 'SRE', 'TMO', 'TSLA', 'UNH', 'V', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-08T00:56:57Z

**Overall:** RED  | Research: NO  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,798.41  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261008T002431-c02691de  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS', 'RISK_LIMITS_RESPECTED']

**Blocking Issues:**
- Execution gates: hard failures: ['RISK_LIMITS_RESPECTED']

**Warnings:**
- 52 wide-spread symbols (['ABBV', 'ABT', 'AMD', 'AMGN', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BLK', 'CAT', 'CL', 'CSCO', 'CVX', 'DE', 'DIS', 'ECL', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'HD', 'HON', 'JNJ', 'LIN', 'LLY', 'LMT', 'LOW', 'MCD', 'MDLZ', 'META', 'MRK', 'NEE', 'NKE', 'NVDA', 'O', 'ORCL', 'SBUX', 'SHW', 'SLB', 'SO', 'SRE', 'TMO', 'TSLA', 'UNH', 'UNP', 'WELL', 'WFC', 'WMT', 'XOM']) — SPREAD_NOT_TOO_WIDE may block execution

**Required Operator Actions:**
- [ ] Fix hard gate failures before any execution: ['RISK_LIMITS_RESPECTED']

---
## System Status — 2026-10-09T01:10:48Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,797.27  drawdown=-0.02%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261009T003932-3413ffe7  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 53 wide-spread symbols (['ABBV', 'ABT', 'ADBE', 'AMD', 'AMGN', 'AMZN', 'APD', 'AVGO', 'AXP', 'BAC', 'BKNG', 'CAT', 'CL', 'CMCSA', 'COP', 'COST', 'CRM', 'CVX', 'DE', 'DUK', 'ECL', 'EQIX', 'FCX', 'GE', 'GS', 'HON', 'INTU', 'ISRG', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'META', 'MRK', 'MS', 'NEE', 'NFLX', 'NKE', 'ORCL', 'SHW', 'SLB', 'SO', 'TMO', 'TMUS', 'TSLA', 'UPS', 'V', 'WELL', 'WFC', 'WMT']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-10T00:45:06Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution

---
## System Status — 2026-10-13T02:32:59Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (4453.4min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-14T00:15:41Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (5756.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-14T23:53:44Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (7174.2min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-15T23:39:30Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (8600.0min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-16T23:31:58Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (10032.4min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-20T00:17:18Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (14397.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-20T23:49:44Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (15810.2min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-21T23:59:01Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (17259.5min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-22T23:58:12Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (18698.7min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-23T23:50:21Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (20130.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-27T00:22:57Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (24483.4min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-28T00:27:52Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (25928.3min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-29T00:51:15Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (27391.7min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-30T00:53:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (28833.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-10-31T00:42:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (30262.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-03T02:53:29Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (34713.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-04T01:17:20Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (36057.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-05T01:26:30Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (37507.0min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-06T01:29:53Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (38950.3min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-07T00:52:18Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (40352.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-10T03:29:38Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (44830.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-11T01:12:17Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (46132.7min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-12T02:13:59Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (47634.4min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-13T01:46:56Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (49047.4min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-14T01:25:35Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (50466.0min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-17T03:45:43Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (54926.2min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-18T02:51:40Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (56312.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-19T02:30:37Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (57731.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-20T02:15:36Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (59156.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-21T02:09:12Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (60589.7min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-24T05:17:19Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (65097.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-25T04:07:21Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (66467.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-26T03:30:32Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (67871.0min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-27T03:36:20Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (69316.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-11-28T03:15:00Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (70735.5min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-01T09:53:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (75453.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-02T16:44:44Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (77305.2min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-03T20:58:22Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (78998.8min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-04T10:37:29Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (79817.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-05T02:52:24Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (80792.9min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-08T07:04:48Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (85365.3min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-09T05:38:07Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (86718.6min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-10T09:28:49Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (88389.3min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-11T10:52:36Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (89913.1min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
## System Status — 2026-12-12T11:00:11Z

**Overall:** YELLOW  | Research: YES  | Paper Execution: NO  | Scheduled: NO (policy)

**Account:** equity=$99,800.68  drawdown=-0.01%  positions=4  open_orders=0
**Trade Plan:** trade_plan-20261010T001934-4c6550da  approved=False
**Dry-run gates:** FAIL  failed=['QUOTE_FRESHNESS']

**Warnings:**
- Dry-run gates failed for market/timing reasons: ['QUOTE_FRESHNESS']
- Risk state is stale (91360.6min old) — run monitor_positions.py
- 60 wide-spread symbols (['AAPL', 'ABBV', 'ABT', 'ADBE', 'AMD', 'AMT', 'AMZN', 'APD', 'AVGO', 'BA', 'BAC', 'BKNG', 'BLK', 'CAT', 'CL', 'CMCSA', 'COP', 'CSCO', 'DE', 'DIS', 'DUK', 'EOG', 'EQIX', 'FCX', 'GE', 'GOOGL', 'GS', 'HON', 'ISRG', 'JNJ', 'JPM', 'KO', 'LLY', 'LMT', 'LOW', 'MA', 'MCD', 'MDLZ', 'MRK', 'MSFT', 'NEE', 'NFLX', 'NKE', 'NVDA', 'O', 'ORCL', 'PEP', 'PLD', 'PM', 'SBUX', 'SHW', 'SLB', 'SO', 'TMUS', 'TSLA', 'UNH', 'UNP', 'UPS', 'V', 'WELL']) — SPREAD_NOT_TOO_WIDE may block execution
- Trade plan has expired

**Required Operator Actions:**
- [ ] Run monitor_positions.py to refresh risk state
- [ ] Re-run generate_trade_plan.py to refresh the plan

---
